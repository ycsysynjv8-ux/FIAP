---
modul: FIAE-5
titel: Datenmodellierung und Normalisierung
bereich: Planen eines Softwareproduktes
pruefungsteil: AP2 Teil 2 – Planen eines Softwareproduktes / Entwicklung und Umsetzung von Algorithmen
reihenfolge: 5
dauer: 150
status: neu
sicherheit: 0
zuletzt:
tags:
  - ap2/modul
  - ap2/fiae
---
# FIAE-5 · Datenmodellierung und Normalisierung

> [!abstract] Überblick
> **Bereich:** [[Übersicht FIAE Planen eines Softwareproduktes]]
> **Prüfung:** beide FIAE-Teile – ER-Modelle bringen 20–27 Punkte
> **Dauer:** ca. 150 min · **Prüfungsrelevanz:** ★★★ – ER-Modell aus Anforderungen, Tabellenmodell mit Schlüsseln und Kardinalitäten, Redundanz und Anomalien, Datenqualität beim Import
> **Prüfungskatalog:** Datenbanken und SQL sind seit dem Katalog 2025 AP2-Stoff.
> **Grundlagen aus AP1:** [[S7 Datenbanken]]

## Lernziele
- [ ] Ich kann aus einer Beschreibung Entitätstypen, Attribute, Schlüssel und Beziehungen mit Kardinalitäten modellieren.
- [ ] Ich kann ein ER-Modell in Tabellen überführen und n:m-Beziehungen auflösen.
- [ ] Ich kann Redundanz, Einfüge-, Änderungs- und Löschanomalien an Beispielen erklären und bis zur 3. Normalform normalisieren.
- [ ] Ich kann Schlüsselkandidaten systematisch finden, funktionale, volle und transitive Abhängigkeiten prüfen und die höchste Normalform einer Relation bestimmen.
- [ ] Ich kann Entitäts-, referentielle und Bereichsintegrität unterscheiden.
- [ ] Ich kann Probleme der Datenqualität erkennen und Lösungen vorschlagen.
- [ ] Ich kann NoSQL-Vorteile und den Speicherbedarf großer Datenmengen abschätzen.

## So wird das geprüft
> [!info] Typische AP2-Aufgabentypen
> - **ER-Modell erstellen:** Punkte je Entitätstyp, Attribut, Primärschlüssel und je Beziehung mit Kardinalität; Attribute an einer n:m-Beziehung.
> - **Tabellenmodell mit Primärschlüssel und Beziehungen**.
> - **Redundanz erklären, Anomalien mit Beispiel** aus einer gegebenen Tabelle.
> - **Datenqualität beim Import** alter Daten: uneinheitliche Formate, Namen statt IDs, fehlende Werte.
> - **NoSQL-Vorteile**, **Speicherbedarf** großer Bilddatenmengen in TiB.

---

## 1. ER-Modell

| Element | Chen-Notation | Bedeutung |
|---|---|---|
| **Entitätstyp** | Rechteck | Klasse gleichartiger Objekte (Patient, Arzt) |
| **Attribut** | Oval, **Schlüssel unterstrichen** | Eigenschaft (Name, Geburtsdatum) |
| **Beziehungstyp** | Raute | Zusammenhang (behandelt) |
| **Kardinalität** | 1, n, m an den Linien | wie viele Entitäten beteiligt sind |

**Kardinalitäten:**
- **1:1** – Patient hat eine Krankenakte
- **1:n** – eine Station hat viele Patienten, ein Patient liegt auf einer Station
- **n:m** – Ärzte behandeln viele Patienten, Patienten werden von mehreren Ärzten behandelt; **Attribute der Beziehung** (Datum, Diagnose) gehören an die Raute bzw. in die Zwischentabelle
In der **Min-Max-Notation** bzw. Krähenfuß-Notation wird zusätzlich angegeben, ob eine Beziehung optional (0) oder verpflichtend (1) ist.

```mermaid
erDiagram
  PATIENT ||--o{ BEHANDLUNG : erhaelt
  ARZT ||--o{ BEHANDLUNG : fuehrt_durch
  KRANKENKASSE ||--o{ PATIENT : versichert
  PATIENT {
    int PID PK
    string Nachname
    string Vorname
    date Geburtsdatum
    int KassenID FK
  }
  ARZT {
    int AID PK
    string Nachname
    string Fachgebiet
  }
  BEHANDLUNG {
    int PID FK
    int AID FK
    datetime Zeitpunkt
    string Diagnose
  }
  KRANKENKASSE {
    int KassenID PK
    string Name
  }
```

### ER-Modell in Tabellen überführen
1. Jeder **Entitätstyp** wird eine Tabelle mit **Primärschlüssel**.
2. **1:n:** Der Primärschlüssel der 1-Seite wird als **Fremdschlüssel** in die n-Tabelle aufgenommen.
3. **n:m:** **Zwischentabelle** mit beiden Fremdschlüsseln (zusammen oft der Primärschlüssel) plus Beziehungsattribute.
4. **1:1:** Fremdschlüssel in eine der beiden Tabellen (mit UNIQUE) oder zusammenlegen.

**Schlüssel:** **Primärschlüssel** (eindeutig, nicht NULL, am besten **künstlich** wie eine ID statt Name), **Fremdschlüssel**, **zusammengesetzter Schlüssel**, **Kandidatenschlüssel** (möglicher Primärschlüssel).

---

## 2. Redundanz, Anomalien, Normalisierung

**Redundanz** = dieselbe Information wird **mehrfach** gespeichert (z. B. die kompletten Kontaktdaten eines Gastes bei jedem Besuch). Folgen: Speicherverschwendung, **Inkonsistenzen** und Anomalien.

| Anomalie | Erklärung | Beispiel (Tabelle Besuch mit Gast- und Leistungsdaten) |
|---|---|---|
| **Änderungsanomalie** | eine Änderung muss in **vielen** Zeilen erfolgen, sonst widersprüchliche Daten | Umbenennung „Caesar Salat“ in jeder Besuchszeile |
| **Einfügeanomalie** | neue Information lässt sich nur mit leeren oder erfundenen Feldern einfügen | neuer Gast ohne Besuch → Besuchsfelder leer |
| **Löschanomalie** | beim Löschen gehen **andere, einmalige** Informationen verloren | letzter Besuch mit „Tiramisu“ gelöscht → Leistung Tiramisu ist weg |

**Normalformen:**
| Normalform | Regel | typische Maßnahme |
|---|---|---|
| **1. NF** | alle Attribute **atomar** (keine Listen, keine zusammengesetzten Werte), keine Wiederholungsgruppen | „Name“ in Vorname/Nachname, Adresse in Straße/PLZ/Ort teilen; Mehrfachwerte in eigene Zeilen |
| **2. NF** | 1. NF + jedes Nichtschlüsselattribut hängt vom **ganzen** (zusammengesetzten) Schlüssel ab | Attribute, die nur von einem Teil des Schlüssels abhängen, auslagern |
| **3. NF** | 2. NF + **keine transitiven Abhängigkeiten** (Nichtschlüsselattribut hängt nicht von einem anderen Nichtschlüsselattribut ab) | PLZ → Ort in eigene Tabelle; Kassenname über KassenID |

Normalisierung vermeidet Anomalien, kostet aber mehr Tabellen und Joins; in Auswertungssystemen wird bewusst **denormalisiert**.

### Schlüssel systematisch bestimmen

| Begriff | Bedeutung | Beispiel (Mitarbeiter) |
|---|---|---|
| **Superschlüssel** | Attributmenge, die jede Zeile eindeutig identifiziert | (PersNr, Nachname) |
| **Schlüsselkandidat** | **minimaler** Superschlüssel – kein Attribut lässt sich weglassen | PersNr · Email · (Nachname, Vorname, GebDatum) |
| **Primärschlüssel** | der gewählte Kandidat: eindeutig, nie NULL, stabil, möglichst kurz | PersNr |
| **Natürlicher Schlüssel** | kommt fachlich ohnehin vor | Email, ISBN, Kfz-Kennzeichen |
| **Künstlicher Schlüssel** (Surrogat) | wird nur zur Identifikation vergeben, ohne fachliche Bedeutung | PersNr, Auto-Increment-ID |
| **Zusammengesetzter Schlüssel** | besteht aus mehreren Attributen | (TN_Nr, Kurs_Nr) in einer Buchung |
| **Fremdschlüssel** | verweist auf den Primärschlüssel einer anderen Tabelle | Projekt.Leiter_PersNr → Mitarbeiter.PersNr |

**Vorgehen in der Prüfung:**
1. Jedes Attribut **einzeln** prüfen: Kommt ein Wert doppelt vor oder kann er leer sein → kein Schlüssel.
2. **Kombinationen** aus zwei, dann drei Attributen prüfen. Ist eine Kombination eindeutig, prüfen, ob sie **minimal** ist.
3. **Fachlich** absichern: Eindeutige Beispieldaten beweisen nichts. (LeserNr, Ausleihdatum) ist in vier Beispielzeilen vielleicht eindeutig, ein Leser kann aber am selben Tag zwei Bücher ausleihen.
4. Natürliche Schlüssel, die sich ändern können (Email, Name), meiden. Im Zweifel einen **künstlichen** Schlüssel einführen und begründen.

### Funktionale Abhängigkeiten

| Begriff | Regel | Prüfung an den Daten |
|---|---|---|
| **Funktional abhängig** `A → B` | Zu jedem Wert von A gibt es **genau einen** Wert von B. | Widerlegt durch **ein Gegenbeispiel**: gleicher A-Wert, verschiedene B-Werte. |
| **Voll funktional abhängig** | B hängt vom **ganzen** zusammengesetzten Schlüssel ab, von keinem Teil allein. | Menge in Bestellposition: weder BestNr noch ArtNr allein bestimmen sie. |
| **Partiell abhängig** | B hängt schon von einem **Teil** des Schlüssels ab → verletzt die **2. NF**. | ArtNr → ArtName, obwohl der Schlüssel (BestNr, ArtNr) ist. |
| **Transitiv abhängig** | S → A und A → B, aber **A ↛ S**; A ist kein Schlüssel → verletzt die **3. NF**. | BestNr → KdNr → KdName; KdNr ↛ BestNr, weil K1 mehrere Bestellungen hat. |

> [!tip] Drei Bedingungen der transitiven Abhängigkeit
> Für „B ist transitiv von S abhängig“ immer **alle drei** nennen: `S → A` ✔ · `A → B` ✔ · `A ↛ S` ✔. Fehlt die dritte, wäre A selbst ein Schlüssel und es läge keine transitive Abhängigkeit vor.

### Normalisieren Schritt für Schritt (Beispiel Kursbuchung)

Ausgangstabelle einer Volkshochschule (Annahme: Gebühr und Dozent hängen am Kurs):

| TN | Teilnehmer | Kurse | Dozent | Gebühr | bezahlt |
|---|---|---|---|---|---|
| 501 | Lea Brandt, 47051 Duisburg | K10 Excel Basis, K12 Python Start | D3 Öztürk, D7 Lang | 120 €, 180 € | ja, nein |
| 502 | Tim Koch, 47057 Duisburg | K10 Excel Basis | D3 Öztürk | 120 € | ja |

Für jeden Schritt: **Verstoß an einer konkreten Zeile zeigen → Fachbegriff nennen → Tabellen mit Schlüsseln angeben.**

1. **1. NF – atomare Werte.** „Lea Brandt, 47051 Duisburg“ ist zusammengesetzt, „K10, K12“ ist eine Wiederholungsgruppe. → Werte aufteilen (Vorname, Nachname, PLZ, Ort, Kurs_Nr, Titel …) und **eine Zeile pro Buchung**. Schlüssel: **(TN_Nr, Kurs_Nr)**, weil weder TN_Nr noch Kurs_Nr allein eindeutig ist.
2. **2. NF – keine partiellen Abhängigkeiten.** `TN_Nr → Vorname, Nachname, PLZ, Ort` und `Kurs_Nr → Titel, Gebühr, Dozent_Nr, Dozent` hängen nur an einem Schlüsselteil, nur `bezahlt` braucht beide. → Zerlegen:
   - Teilnehmer(<u>TN_Nr</u>, Vorname, Nachname, PLZ, Ort)
   - Kurs(<u>Kurs_Nr</u>, Titel, Gebühr, Dozent_Nr, Dozent)
   - Buchung(<u>TN_Nr</u>↑, <u>Kurs_Nr</u>↑, bezahlt)
3. **3. NF – keine transitiven Abhängigkeiten.** `Kurs_Nr → Dozent_Nr → Dozent` (D3 hält mehrere Kurse) und `TN_Nr → PLZ → Ort`. → Auslagern:
   - Teilnehmer(<u>TN_Nr</u>, Vorname, Nachname, PLZ↑) · Ort(<u>PLZ</u>, Ort)
   - Kurs(<u>Kurs_Nr</u>, Titel, Gebühr, Dozent_Nr↑) · Dozent(<u>Dozent_Nr</u>, Name)
   - Buchung(<u>TN_Nr</u>↑, <u>Kurs_Nr</u>↑, bezahlt)

Notation: <u>unterstrichen</u> = Primärschlüssel, ↑ = Fremdschlüssel. PLZ → Ort auszulagern ist Lehrbuchstandard; in der Praxis bleibt der Ort oft stehen. In der Prüfung auslagern oder die Entscheidung kurz begründen.

> [!example] Komplette Übungen zum Durchrechnen
> [[Aufgaben Planen eines Softwareproduktes#P5.6 ★ – Funktionale und volle Abhängigkeit (6 Punkte)|P5.6 Abhängigkeiten]] · [[Aufgaben Planen eines Softwareproduktes#P5.7 ★★ – Transitive Abhängigkeit (6 Punkte)|P5.7 transitive Abhängigkeit]] · [[Aufgaben Planen eines Softwareproduktes#P5.8 ★★★ – Kundenaufträge normalisieren (12 Punkte)|P5.8 Kundenaufträge]] · [[Aufgaben Planen eines Softwareproduktes#P5.9 ★★★ – Wartung von Rädern normalisieren (10 Punkte)|P5.9 Wartung von Rädern]] · [[Aufgaben Planen eines Softwareproduktes#P5.10 ★★★ – Fahrzeugverwaltung (10 Punkte)|P5.10 Fahrzeugverwaltung]]

### Normalform bestimmen (Diagnose)

| Prüffrage | Wenn nein … |
|---|---|
| Sind alle Werte **atomar**, gibt es keine Wiederholungsgruppen? | keine NF (0. NF) |
| Ist der Schlüssel **zusammengesetzt** und hängt ein Nichtschlüsselattribut nur von **einem Teil** ab? | höchstens 1. NF |
| Hängt ein Nichtschlüsselattribut von einem **anderen Nichtschlüsselattribut** ab? | höchstens 2. NF |
| sonst | 3. NF |

Beispiele: Rechnung(<u>ReNr</u>, Datum, KdNr, KdOrt) → **2. NF** (einfacher Schlüssel, aber `KdNr → KdOrt` transitiv) · Teilnahme(<u>SchülerNr</u>, <u>KursNr</u>, Note, Kursname) → **1. NF** (`KursNr → Kursname` partiell) · Kunde(<u>KdNr</u>, Name, Telefonnummern) mit „0203-1, 0171-2“ → **keine NF**.

> [!info] Merke
> Eine Tabelle mit **einfachem** (einspaltigem) Primärschlüssel ist automatisch in der 2. NF, sobald sie in der 1. NF ist – partielle Abhängigkeiten gibt es nur bei zusammengesetzten Schlüsseln.

### Konsistenz und Integrität

**Konsistenz** ist der Zustand widerspruchsfreier Daten. **Integritätsregeln** sind die Mittel, mit denen das DBMS ihn sichert.

| Regel | verletzt, wenn … | im DBMS umgesetzt durch |
|---|---|---|
| **Entitätsintegrität** | ein Primärschlüssel doppelt vorkommt oder NULL ist | `PRIMARY KEY` |
| **Referentielle Integrität** | ein Fremdschlüssel auf einen nicht vorhandenen Datensatz zeigt oder ein referenzierter Datensatz gelöscht wird | `FOREIGN KEY … REFERENCES` mit `ON DELETE RESTRICT / CASCADE / SET NULL` |
| **Bereichs- bzw. Domänenintegrität** | ein Wert außerhalb des erlaubten Wertebereichs liegt (Menge = −3) | Datentyp, `CHECK`, `NOT NULL`, `DEFAULT` |
| **Inkonsistenz durch Redundanz** | dieselbe Information an zwei Stellen verschieden steht („Megabit GmbH“ / „Megabyte GmbH“) | Normalisierung |

---

## 3. Datenqualität

Beim **Import von Altdaten** (z. B. Excel-Listen) typische Mängel:
- **uneinheitliche Formate** (2023-4-13 vs. 31.7.23) → Import bricht ab oder muss aufwendig umwandeln
- **ungültige Werte** (31.4.)
- **Namen statt IDs**, unterschiedliche Schreibweisen (Müller/Mueller) → Dubletten, falsche Zuordnung
- **Freitext** für gleiche Sachverhalte → Auswertungen („wie oft kein Ticket?“) unmöglich
- **fehlende Pflichtwerte** → Nachvollziehbarkeit geht verloren
Lösungen: Daten **bereinigen** (manuell oder per Skript), Importprogramm mit **Validierung und Fehlerbehandlung**, Mappingtabellen, künftig **Auswahllisten und Pflichtfelder** in der Eingabemaske. Abwägen: Lohnt sich der Aufwand im Verhältnis zum Wert der Daten?

---

## 4. NoSQL und große Datenmengen

### Open Data und verknüpfte Daten

**Open Data** sind Daten, die unter einer offenen Lizenz so bereitgestellt werden, dass sie weiterverwendet werden dürfen. Ein öffentlich erreichbares Portal allein macht Daten noch nicht „offen“: Lizenz, Nutzungsbedingungen und erforderliche Namensnennung müssen geprüft werden. Vor dem Zusammenführen sind außerdem Datenqualität, Erhebungszeitraum, Definitionen, Herkunft und Personenbezug zu klären.

**Fünf Sterne für Linked Open Data (Berners-Lee):** ★ offene Lizenz im Web · ★★ strukturierte, maschinenlesbare Daten · ★★★ offenes Format wie CSV statt proprietärem Tabellenformat · ★★★★ stabile HTTP-URIs für Datensätze und Dinge · ★★★★★ Verknüpfungen zu anderen Datensätzen. Die Stufen bauen aufeinander auf. Bei vier und fünf Sternen kommen Identifikatoren und Verknüpfungen hinzu; die Daten müssen weiterhin offen lizenziert sein. [W3C: 5-Star Linked Data](https://www.w3.org/2011/gld/wiki/5_Star_Linked_Data)

**Lizenzen lesen:** Ohne Lizenzangabe gilt „alle Rechte vorbehalten“ – die Daten dürfen dann nicht weiterverwendet werden.

| Lizenz | kommerziell | bearbeiten | Pflichten | offen im Sinne von Open Data |
|---|---|---|---|---|
| **CC0** / **DL-DE Zero 2.0** | ja | ja | keine | ja |
| **CC BY** / **DL-DE BY 2.0** | ja | ja | Namensnennung | ja |
| **CC BY-SA** | ja | ja | Namensnennung, Bearbeitung unter **gleicher** Lizenz weitergeben (Share Alike) | ja |
| **CC BY-NC** | **nein** (Non-Commercial) | ja | Namensnennung | nein |
| **CC BY-ND** | ja | **nein** (No Derivatives) | Namensnennung | nein |

**Quellenangabe nach TULLU:** **T**itel · **U**rheber · **L**izenz · **L**ink zur Lizenz · **U**rsprung (Fundstelle), bei Änderungen zusätzlich „bearbeitet“. Beispiel: „Ladesäulen NRW“, Land NRW, CC BY 4.0, creativecommons.org/licenses/by/4.0, Portal-URL.

**Heterogene Daten** liegen in unterschiedlichen Formaten oder mit abweichender Struktur vor, etwa Messwerte als CSV, Stationsbeschreibungen als XML und Geräteinformationen als JSON. Gleiche Namen reichen nicht als sicherer Schlüssel. Eine Verknüpfung (Record Linkage) braucht nachvollziehbare Schlüssel oder eine dokumentierte Zuordnungsregel, zum Beispiel Stations-ID + Messzeitpunkt für einen Messwert. Stationsbeschreibungen werden über die Stations-ID angebunden; abweichende Stationsnamen müssen zunächst auf stabile IDs abgebildet werden. Doppelte, nicht zugeordnete und widersprüchliche Datensätze werden protokolliert und fachlich geprüft, statt stillschweigend verworfen.

Ein **Metadatensatz** hält zum Beispiel Titel, Herausgeber, Erstellungszeitraum, Aktualisierungsdatum, Format, Lizenz, Felddefinitionen und Herkunft fest. Für wiederverwendbare Daten dokumentiert er auch Maßeinheiten, Zeitzone, fehlende Werte und stabile Kennungen.

**NoSQL-Vorteile:** **flexibles Schema** (neue Felder ohne Migration), schnellere Umsetzung neuer Funktionen, gute **horizontale Skalierung**, schnelle Abfragen bei komplexen oder verschachtelten Strukturen, Datenstruktur passt zum Programm (Dokumente = Objekte). Arten: Dokument (MongoDB), Key-Value (Redis), Spalten (Cassandra), Graph (Neo4j).

### Speicherbedarf abschätzen
Bildgröße = Breite × Höhe × Farbtiefe ÷ 8 (unkomprimiert) · × Anzahl Bilder je Aufnahmeserie × Serien pro Woche × 52 Wochen → in TiB umrechnen (÷ 1 024⁴).
> Beispiel: 4 000 × 3 000 Pixel × 24 Bit = 36 000 000 Byte ≈ 34,33 MiB je Bild; 500 Bilder × 3 Serien × 52 Wochen = 78 000 Bilder → 2 808 000 000 000 Byte ≈ **2,55 TiB** pro Jahr.

---

> [!warning] Typische Fehler in Prüfungen
> - n:m direkt mit Fremdschlüssel lösen statt mit **Zwischentabelle**.
> - Fremdschlüssel auf der falschen Seite einer 1:n-Beziehung (er gehört auf die **n-Seite**).
> - Attribute einer Beziehung (Datum der Behandlung) an eine der Entitäten hängen.
> - Anomalien nur definieren statt **am Beispiel der Tabelle** zu erklären.
> - Namen als Primärschlüssel verwenden.
> - Einen Schlüssel nur aus den Beispieldaten ableiten, ohne die fachliche Eindeutigkeit zu prüfen.
> - Bei der transitiven Abhängigkeit die Bedingung **A ↛ S** vergessen.
> - Nach der 1. NF nur eine Tabelle abgeben: Ab der 2. NF wird **zerlegt**, jede Tabelle braucht einen Primärschlüssel, die Verbindung entsteht über Fremdschlüssel.

### Ergänzung: Datentypen für Medien und Koordinaten
**BLOB** für Binärdaten (Fotos, PDFs), **DECIMAL(9,6)** oder ein Geodatentyp für Koordinaten, **DECIMAL(10,2)** für Geldbeträge.

### Ergänzung: Tabellenkalkulation in Prüfungsaufgaben
- **Zellbezüge beim Kopieren:** `B2` relativ (wandert beim Kopieren mit), `$B$2` **absolut** (bleibt fest, z. B. für Steuersatz oder Nachschlagematrix), `$B2` / `B$2` gemischt (nur Spalte bzw. nur Zeile mit `$` fixiert).
- **Wichtige Formeln:** `=SUMME(B2:B20)`, `=MITTELWERT(B2:B20)`, `=ZÄHLENWENN(B2:B40;"Jugend")`, `=SUMMEWENN(A2:A40;"Ost";C2:C40)`, verschachteltes `=WENN(B2>=92;1;WENN(B2>=81;2;...))`.
- **Nachschlagen mit `SVERWEIS` (`VLOOKUP`):** `=SVERWEIS(Suchkriterium; $A$2:$C$10; Spaltenindex; FALSCH)` – der 4. Parameter **`FALSCH` (`0`)** erzwingt eine **exakte Übereinstimmung** (wichtig bei Artikelnummern/IDs, sonst liefert `WAHR` bei unsortierten Daten falsche Näherungswerte!). Ausführlich in [[AP2 FIAE Querschnittsthemen#2. Tabellenkalkulation]].

## Verwandte Themen
- [[FIAE-12 SQL für Entwickler]] – das Modell mit SQL anlegen und abfragen
- [[FIAE-4 Objektorientierter Entwurf und Entwurfsmuster]] – Klassenmodell
- [[FISI-8 Datenbanken und Modellierung]] – Betrieb von Datenbanken
- [[S7 Datenbanken]] – Grundlagen aus AP1

## Zusammenfassung
- ER: Entität (Rechteck), Attribut (Oval, Schlüssel unterstrichen), Beziehung (Raute), Kardinalität 1:1, 1:n, n:m.
- Tabellen: je Entität eine Tabelle; ==🟢1:n → FK auf n-Seite; n:m → Zwischentabelle== (+ Beziehungsattribute).
- Redundanz → Änderungs-, Einfüge-, Löschanomalie. ==🟢1. NF atomar, 2. NF voll abhängig, 3. NF keine transitiven Abhängigkeiten==.
- Schlüssel: einzeln, dann Kombinationen prüfen; Kandidat = eindeutig + minimal; fachlich absichern. FD widerlegt man mit einem Gegenbeispiel; transitiv = S → A → B und A ↛ S.
- Integrität: Entität (PK eindeutig, nicht NULL), referentiell (FK zeigt auf vorhandenen PK), Bereich (CHECK, Datentyp).
- Lizenzen: CC0/BY/BY-SA offen, NC und ND nicht; Quellenangabe nach TULLU.
- Datenqualität: Formate, Dubletten, Freitext, fehlende Werte → bereinigen, validieren, Auswahllisten. Open Data braucht eine offene Lizenz und brauchbare Metadaten; heterogene Daten über stabile Schlüssel und dokumentierte Zuordnungsregeln verbinden.
- Fünf Sterne: offene Lizenz → strukturiert → offenes Format → URIs → Verknüpfungen mit anderen Datensätzen.
- NoSQL: flexibel, skalierbar. Speicher: ==🔵Pixel × Bit ÷ 8 × Anzahl → TiB==.

## Direkt üben
```dataviewjs
await dv.view("AP2/99 System/views/trainer", { typen: ["fd-pruefen", "schluessel-finden", "normalform", "datenmenge", "speicherbedarf", "einheiten"] })
```

## Selbstcheck
```dataviewjs
await dv.view("AP2/99 System/views/quiz", { modul: "FIAE-5" })
```

**Weitere Aufgaben:** [[Aufgaben Planen eines Softwareproduktes#FIAE-5 Datenmodellierung und Normalisierung]] · **Karteikarten:** [[Karten Planen eines Softwareproduktes]]

## Einschätzung
```dataviewjs
await dv.view("AP2/99 System/views/selbstcheck")
```

---
← [[FIAE-4 Objektorientierter Entwurf und Entwurfsmuster]] · Weiter: [[FIAE-6 Benutzeroberflächen, Barrierefreiheit und Usability]] →

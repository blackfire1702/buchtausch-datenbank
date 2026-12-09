# Arbeitsnotizen Konzeptionsphase

> Rohentwurf, Grundlage für die spätere Anforderungsspezifikation. Bitte selbst prüfen, kürzen, ergänzen.

## 1. Entscheidung Datenbanksystem

**Gewählt: PostgreSQL 19 + PostGIS 3.7, Oberfläche pgAdmin 4**
(installiert am 09.12.2026, Testdatenbank `buchtausch` angelegt, PostGIS-Erweiterung aktiviert)

- **Kartensuche:** PostGIS kann Standorte als Geodaten speichern und Abfragen wie „Bücher im Umkreis von 2 km“ direkt in SQL beantworten (`ST_DWithin`).
- **Standardnähe:** PostgreSQL hält sich eng an den SQL-Standard (CHECK-Constraints, eigene Datentypen, `ENUM`, Zeitbereiche) – gut für eine saubere Modellierung und Dokumentation.
- **Kostenlos und verbreitet:** Open Source, gute Werkzeuge (pgAdmin, DBeaver), läuft lokal unter Windows.

*Alternative:* MySQL/MariaDB mit MySQL Workbench – einfacher, aber schwächere Geo-Funktionen.

## 2. Rollen, Aktionen und benötigte Daten

### Gast (nicht angemeldet)
| Aktion | Benötigte Daten |
|---|---|
| Bücher in der Nähe suchen (Liste/Karte) | Buch, Exemplar, Standort (grob), Genre |
| Buchdetails ansehen | Titel, Autor, Verlag, ISBN, Beschreibung, Zustand |
| Registrieren | Name, E-Mail, Passwort-Hash, Adresse/Standort |

### Verleihende:r (angemeldet, bietet Bücher an)
| Aktion | Benötigte Daten |
|---|---|
| Exemplar eines Buchs anlegen | Buch (per ISBN), Zustand, Foto, Besitzer:in |
| Leihangebot erstellen (Dauer, Abholort) | Leihangebot, Standort, max. Leihdauer |
| Abholzeiten festlegen | Zeitslot (Datum, Von–Bis) |
| Ausleihanfragen annehmen/ablehnen | Ausleihe (Status) |
| Rückgabe bestätigen | Ausleihe (Rückgabedatum) |
| Ausleihende bewerten | Bewertung |
| Nachrichten schreiben | Nachricht |

### Ausleihende:r (angemeldet, leiht Bücher)
| Aktion | Benötigte Daten |
|---|---|
| Bücher suchen und filtern (Genre, Autor, Umkreis) | Buch, Genre, Autor, Standort |
| Ausleihe anfragen und Zeitslot wählen | Ausleihe, Zeitslot |
| Ausleihe verlängern | Ausleihe (Fälligkeitsdatum) |
| Verleihende bewerten | Bewertung |
| Merkliste / Wunschliste führen *(optional)* | Merkliste |
| Nachrichten schreiben | Nachricht |

*Hinweis:* Verleihende und Ausleihende sind meist **dieselbe Person** in zwei Rollen – in der Datenbank also eine Tabelle `Benutzer`, die Rolle ergibt sich aus der Handlung.

### Admin
| Aktion | Benötigte Daten |
|---|---|
| Benutzer sperren/entsperren | Benutzer (Status) |
| Gemeldete Inhalte prüfen | Meldung *(optional)* |
| Stammdaten pflegen (Genres, Verlage) | Genre, Verlag |
| Statistiken ansehen | Ausleihe, Bewertung |

## 3. Entitäten (erste Sammlung, mind. 10 nötig)

1. **Benutzer** – Person mit Konto
2. **Standort** – Adresse/Koordinaten (Abholort)
3. **Buch** – das Werk (ISBN, Titel, Jahr)
4. **Exemplar** – ein konkretes physisches Buch einer Person
5. **Autor**
6. **Verlag**
7. **Genre**
8. **Leihangebot** – Exemplar wird zu Bedingungen angeboten
9. **Zeitslot** – Abholzeitfenster
10. **Ausleihe** – Vorgang Anfrage → Abholung → Rückgabe
11. **Bewertung** – nach einer Ausleihe
12. **Nachricht** – zwischen zwei Benutzern

*Optional/Reserve:* Merkliste, Meldung, Rolle (falls Admin-Rechte als eigene Tabelle).

*Absehbare Zwischentabellen (n:m):* Buch–Autor, Buch–Genre.

Beziehungen und Attribute folgen in der nächsten Sitzung.

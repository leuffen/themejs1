---
name: themejs1-edit-site
description: >-
  Bestehende Kundenseiten mit @leuffen/themejs1 bearbeiten oder aus dessen
  _tpl-Vorlagen ergänzen. Für Markdown-Inhalte, Bilder, Front Matter und
  redaktionelle Überarbeitungen verwenden; Jekyll-Struktur, Kundendaten und
  JodaStyle-Elemente erhalten. Nicht für ThemeJS2 oder die Entwicklung neuer
  Renderer verwenden.
---

# ThemeJS1-Kundenseiten bearbeiten

## Projekt und Auftrag einordnen

1. Lies die Kundenanweisungen, die vorhandene Seite und gegebenenfalls
   `.shiller.yml`. Ermittle `doc_root`, `template_dir` und die tatsächlich
   referenzierten Kontextdateien: Das
   [ThemeJS1-Gerüst](../../_tpl/_root/.shiller.yml) verwendet
   `doc_root: docs`, `context_file` (Singular) und
   `./node_modules/@leuffen/themejs1/_tpl`. Übernimm die lokale Konfiguration.
2. Lies vorhandene Seiten-Sidecars und Redaktionshinweise im Front Matter.
   Beachte in Altseiten sowohl `_shiller_instructions` als auch
   `_schiller_instructions`; erhalte diese und weitere
   `shiller`-/`schiller`-Metadaten.
3. Lies bei Änderungen an Front Matter, Navigation, Layouts oder Styles die
   [Seitenmetadaten und Layout-Kette](references/front-matter-layouts.md).
   Prüfe die installierten Versionen und die tatsächliche Layout-Kette des
   Kunden. Die Vorlagen im Paket sind Referenzen; kopierte Kundenlayouts können
   älter oder angepasst sein. Schreibe in die Kundenquellen, nicht in
   `node_modules`, generierte Bundles oder `_site`.
4. Lies vor Änderungen an Überschriften, Trennern, Layouts oder Elementen
   [ThemeJS1 JodaStyle](../themejs1-jodastyle/SKILL.md). Prüfe Responsive immer
   anhand der dort verlinkten Referenz **Responsive (?)**.

## Vorlagen gezielt verwenden

| Aufgabe | Referenz im ThemeJS1-Paket |
| --- | --- |
| Startseite, Team, Kontakt, Downloads, Galerie | [`_tpl/pages/`](../../_tpl/pages) |
| Leistungsseiten | [`_tpl/leistungen/`](../../_tpl/leistungen) |
| Online-Service und Formulare | [`_tpl/service/`](../../_tpl/service) |
| Karriere oder bestehende Rechtsseiten | [`_tpl/karriere/`](../../_tpl/karriere), [`_tpl/legal/`](../../_tpl/legal) |
| Layouts, Includes, zentrale Daten | [`_tpl/_root/docs/`](../../_tpl/_root/docs) |

Übernimm bei beauftragten neuen Blöcken die passende vollständige Struktur.
Die Vorlagen enthalten historische Kundennamen, Bilder, Behauptungen und
offene Platzhalter; sie belegen keine Angaben für den aktuellen Kunden.
Ermittle Pfad, Permalink, Sprache und Navigation aus dem Kundenbestand.
Ein `index.de.md` in einem Unterverzeichnis ist nicht automatisch die Startseite.

## Bestand erhalten

Bei Textaufträgen nur die beauftragten sichtbaren Texte und belegten Datenwerte
ändern. Erhalte YAML-Begrenzer, Schlüssel, Typen, Verschachtelung,
Überschriftenebenen, Trenner, Attributzeilen, Liquid, Includes, Formularfelder,
Layoutnamen und Klassen. Neue Sections, CTAs, Farben oder Layoutänderungen
nur im entsprechenden Auftrag ergänzen. Auch `layout: article` im Front
Matter und `layout="use: #…"` im Inhalt erfüllen unterschiedliche Aufgaben.

Pflege Adresse, Telefon und Öffnungszeiten an der bereits vorgesehenen Stelle
in `docs/_data/`, wenn ihre Änderung beauftragt ist. Erhalte bestehende
`site.data`-Referenzen und Includes wie `el/address.html`; dupliziere
Stammdaten nicht im Fließtext. Ändere Rechtsseiten nur im beauftragten Umfang.

## Texte und Bilder

- Übernimm Zielgruppe, Sprache und Ton des Kunden. Im Praxis-Gerüst sind
  `Sie` für Leser und `wir` für die Praxis vorgesehen. Schreibe freundlich,
  konkret und verständlich; jeder Absatz soll eine relevante Information,
  Einordnung oder nächste Handlung bieten.
- Erhalte belegte Details und notwendige Einschränkungen. Erfinde keine
  Leistungen, Personen, Titel, Qualifikationen, Ausstattung, Bewertungen,
  Preise, Öffnungszeiten oder Kontaktziele. Übernimm Namen und Titel exakt.
- Erkläre Fachbegriffe passend zur Zielgruppe. Vermeide austauschbare
  Werbesätze, unbelegte Superlative und künstliche Dringlichkeit. Eine
  Terminanfrage ist keine bestätigte Buchung; medizinische Aussagen dürfen
  keine individuelle Diagnose oder Heilgarantie behaupten.
- Bei argumentierenden Texten vom konkreten Leseranliegen zum gewünschten
  Ergebnis und erst dann zu geeigneten Lösungswegen führen. Für neutrale
  Informationen keine künstliche Problemgeschichte erfinden. Nutze
  Suchbegriffe natürlich; ändere Metadaten nur im beauftragten Umfang.
- Behandle lokale Bilder, andere CDN-Pfade und unklare Referenzen als
  geschützte Kundenbilder. Nur `/leu-stock/` im Pfad oder `AdobeStock_`
  im Dateinamen kennzeichnen hier Stock; der CDN-Hostname allein genügt nicht.
  Ersetze Kundenbilder nur bei ausdrücklichem Auftrag zum konkreten Bild.
- Wähle Bilder bei beauftragten Bildänderungen aus dem Projektkontext oder
  vorhandenen Referenzen. Lies bei fehlenden Bildern oder freigegebenem
  Stockersatz den lokalen [Stockfoto-Katalog](references/bildvorlagen-stockfotos.md)
  aus ThemeJS2. Wähle ein fachlich passendes Motiv; bei fehlendem belegtem
  Personenporträt die passenden Personenplatzhalter aus dem Katalog nutzen.
  Übernimm die belegte URL; erfinde keine Zuschnitte
  oder Dateipfade. Alt-Texte beschreiben das Motiv; Stockpersonen dürfen nicht
  als tatsächliche Ärzte oder Mitarbeiter ausgegeben werden.

## Abschluss prüfen

1. Vergleiche Ausgangsdatei und Ergebnis auf unbeauftragte Struktur-,
   Metadaten-, Bild- und Formularänderungen.
2. Prüfe Front Matter, Attributzuordnung, Include-Auflösung, bestehende
   Linkziele und Bildpfade. Kontrolliere anhand der JodaStyle-Regeln,
   zu welchem Abschnitt neue oder verschobene Inhalte gehören.
3. Prüfe bei Darstellungseffekten die vorhandene Vorschau schmal und breit:
   Bilder, Karten, Akkordeons und Formulare müssen in ihren vorgesehenen
   Bereichen bleiben. Versende keine Testformulare ohne Auftrag.
4. Benenne nicht ausgeführte Prüfungen. Ein Link auf eine Referenz ersetzt
   deren gezieltes Lesen nicht.

Grundlagen: [bestehende Bearbeitungshinweise](../../edit_instructions.md);
übertragene Bestands- und Schreibregeln aus
[ThemeJS2 edit-site](https://github.com/leuffen/themejs2/blob/231d84b983f705d4216cae73e7447e568df6c550/skills/edit-site/SKILL.md)
und [Website-Texte](https://github.com/leuffen/themejs2/blob/231d84b983f705d4216cae73e7447e568df6c550/skills/generate-website-content/references/website-copy.md).

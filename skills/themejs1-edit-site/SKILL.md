---
name: themejs1-edit-site
description: >-
  Bestehende Kundenseiten mit @leuffen/themejs1 bearbeiten oder aus dessen
  _tpl-Vorlagen ergänzen. Für Markdown-Inhalte, Bilder, Front Matter,
  Urlaubsschaltung, Öffnungszeiten und redaktionelle Überarbeitungen verwenden; Jekyll-Struktur, Kundendaten und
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

## Urlaubsschaltung und aktuelle Meldungen

Pflege Urlaubszeiten, Praxisschließungen und zeitlich begrenzte Hinweise in
`docs/_data/openhours.yml` unter `vacation:`. Erhalte `_editor: openhours/v1`
und die normalen Öffnungszeiten unter `table` und `json`. Nicht dieselbe
Meldung zusätzlich in den Markdown-Seiten pflegen.

- `title`: Sichtbarer Titel der Meldung. **Nenne den tatsächlichen
  Urlaubs-/Schließungszeitraum immer im Titel** (einschließlich Jahr, wenn
  zur Eindeutigkeit nötig). Die Schaltzeiten werden nicht automatisch
  als Datumstext angezeigt.
- `from` und `till`: Steuerdaten für die Anzeige, als zitierte ISO-Datumswerte
  `YYYY-MM-DD`. `from` ist der Beginn der Popup-Freigabe, nicht der Beginn
  der Vorankündigung; `till` ist das Ende der Anzeige einschließlich dieses
  Tages (Liweco setzt das Ende auf 23:59:59.999 in Browser-Lokalzeit).
  Die Daten dürfen bewusst vom tatsächlichen Schließungszeitraum abweichen,
  müssen dann aber zum gewünschten Anzeigezeitraum passen.
- `text`: Ausführlicher Popup-Text, beispielsweise Vertretung und
  Wiedereröffnung. Nur bestätigte Angaben übernehmen. `short_text` als
  vorhandenes Schemafeld erhalten; Liweco 3.0.3 verwendet es hier nicht.

| Zeitpunkt | Aktuelles (`<liweco-news>`) | Popup (`<liweco-vacation-modal>`) |
| --- | --- | --- |
| Vor from | Titel | Nein |
| Von from bis einschließlich till | Titel | Titel und text beim Seitenaufruf |
| Nach till | Keine Anzeige dieser Meldung | Nein |
| Ohne from, bis einschließlich till | Titel | Keine eigenständige Popup-Auslösung |

Beispiel (fiktiver Zeitraum, nur den vacation-Eintrag ergänzen):

```yaml
vacation:
  - from: '2027-07-12'
    till: '2027-07-23'
    title: 'Praxisurlaub vom 12. bis 23.07.2027'
    short_text: ''
    text: |-
      Ab **26.07.2027** sind wir wieder für Sie da.
```

Für eine reine Meldung ohne Popup lasse `from` am Eintrag weg (alternativ
`from: null`, falls das Kundenwerkzeug es zulässt). Verwende keinen
erfundenen Starttermin. Das alte JSON-Schema verlangt zwar einen String
für from; die Liweco-Laufzeit akzeptiert den fehlenden/null-Wert.
Prüfe deshalb die Kompatibilität des verwendeten Editors. Bei mehreren
gleichzeitigen Meldungen ist Vorsicht nötig: `isVacation()` ignoriert
null-Starts, aber `getVacation()` wählt den ersten zeitlich passenden
Eintrag ohne diesen Filter. Vermeide überlappende Popup-Zeiträume und
prüfe die Auswahl insbesondere bei vorangestellten reinen Meldungen.

**Formatierung:** Verwende in title und text einfachen Text sowie
`**fett**`, `*kursiv*` und bei Bedarf `***fett-kursiv***`. In text sind
Zeilenumbrüche (YAML-Block `|-`) und `---` als horizontale Trennlinie
unterstützt. Es ist kein vollständiger Markdown-Renderer; keine
Markdown-Überschriften, Links, Listen, Tabellen, Bilder oder eigenes HTML
einfügen. Halte den Titel einzeilig und verständlich auch ohne Popup.

**Integration prüfen:** Das Standardlayout übergibt die YAML-Daten in
`0_blanc.html` als `window.openhours` und bindet das Popup in
`2_script.html` ein. Die aktuelle Meldung benötigt
`<liweco-news>Keine aktuellen Meldungen</liweco-news>` an der vorgesehenen
Stelle im Seiteninhalt. Fehlt das Element in einem älteren Kundenlayout,
erscheint dort keine Liste; nicht ungefragt ein neues Layout einbauen.
Die Anzeige erfolgt bei Initialisierung anhand der Browserzeit, nicht
durch einen Server-Zeitplan. Reine ISO-Datumsstrings werden beim Start
als UTC interpretiert; keine sekundengenaue lokale Mitternacht versprechen.
Prüfe die tatsächliche installierte Version, Anzeige vor/während/nach
dem Zeitraum und eine Meldung ohne from in der Vorschau.

Quellen: [YAML-Gerüst](../../_tpl/_root/docs/_data/openhours.yml),
[Datentypen](../../_tpl/_root/docs/_data/openhours.yml.d.ts),
[JSON-Schema](../../_tpl/_root/docs/_data/openhours.yml.d.json),
[Liweco 3.0.3 Zeitsteuerung](https://github.com/leuffen/liweco-base/blob/eda00eea1e95a98ef523d8f085ded6d324dc6f47/src/business/office-hours.ts),
[News](https://github.com/leuffen/liweco-base/blob/eda00eea1e95a98ef523d8f085ded6d324dc6f47/src/components/liweco-news.ts),
[Popup](https://github.com/leuffen/liweco-base/blob/eda00eea1e95a98ef523d8f085ded6d324dc6f47/src/components/liweco-vacation-modal.ts),
[Markdown-Konverter](https://github.com/leuffen/liweco-base/blob/eda00eea1e95a98ef523d8f085ded6d324dc6f47/src/helper/functions.ts).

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
- Verwende bei vorgeschlagenen oder ausgeführten Bildänderungen dasselbe Bild
  oder Motiv auf einer Seite höchstens einmal, einschließlich Hero-Bild,
  eingebetteter Bilder und Platzhalter. Prüfe alle vorhandenen und geplanten
  Bildpositionen der Seite; andere URLs oder Zuschnitte desselben Bildes
  zählen nicht als anderes Motiv. Wähle bei einer Doppelung ein anderes
  passendes, belegtes Bild oder belasse ein vorhandenes Stockfoto, sofern es
  keine neue Doppelung verursacht. Geschützte vorhandene Kundenbilder nicht
  ungefragt ändern; bereits bestehende, nicht freigegebene Doppelungen melden.
- Füge bei jedem Vorschlag für Bildänderungen und nach deren Umsetzung der
  abschließenden Zusammenfassung eine vollständige Bildübersicht hinzu: Nenne
  für jedes in Betracht gezogene Bild Dateiname, Pfad oder URL, die konkrete
  Zielseite und Position (z. B. Hero oder Abschnittsüberschrift) und den Status
  (vorgeschlagen, eingesetzt, unverändert belassen oder nicht verwendet).
  Führe auch nicht verwendete Bilder mit kurzer Begründung und bewusst
  beibehaltene Stockfotos auf. Unterscheide Vorschläge klar von tatsächlich
  ausgeführten Änderungen; bei der Umsetzung die Zuordnungen am Ergebnis prüfen.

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

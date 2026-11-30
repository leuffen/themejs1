---
name: themejs1-jodastyle
description: >-
  Markdown-Baumstruktur und vorhandene Inhaltselemente von @leuffen/themejs1
  mit JodaStyle bearbeiten. Bei joda-split, joda-content,
  layout="use: #sec-card-2col", Überschriften, HR-Gruppen, Akkordeons,
  Formularen oder Elementoptionen verwenden. Responsive nur nach Prüfung
  der Kundenversion und Layout-Aktivierung einsetzen; nicht auf ThemeJS2
  Content Pane übertragen.
---

# ThemeJS1 mit JodaStyle

Lies für allgemeine Inhalts- und Bildänderungen
[ThemeJS1-Seiten bearbeiten](../themejs1-edit-site/SKILL.md).
Wähle vorhandene Elemente aus der [Elementreferenz](references/elements.md).
Lies vor Breakpoint-Änderungen **[Responsive (?)](references/responsive.md)**.
Diese Anleitung beschreibt die Verwendung vorhandener Elemente, keine
Definition neuer Templates.

## Vom Markdown zur sichtbaren Seite

1. Jekyll/Kramdown rendert Markdown und `{: …}`-Attribute zu HTML.
2. Das Kundenlayout setzt den Inhalt in `<joda-split>`. JodaStyle erweitert
   vorhandene Kurzformen wie `[input …]` und baut aus den direkten
   HTML-Überschriften und Trennern den Abschnittsbaum.
3. Jeder Block erhält zunächst `.content` für Überschrift und normalen
   Inhalt sowie `.children` für untergeordnete Blöcke; leere Bereiche
   werden entfernt.
4. `<joda-content>` wartet auf diese Aufteilung. `layout="use: #id"`
   wird zu `--joda-use: #id`, weitere Optionen zu `--layout-<name>`.
   Der Renderer wendet das vorhandene Template an: Selektoren verteilen
   Überschriften, Bilder, Asides und Kinder auf dessen Slots. Restinhalt
   landet nur dann im Default-Slot, wenn das Element einen besitzt.
5. Theme-CSS und die aktivierte Responsive-Verarbeitung bestimmen die
   Darstellung. Ein unbekanntes Template erzeugt `Template not found`.

Damit beeinflussen Überschriftenebenen und Bildpositionen die Darstellung.
Erhalte diese Struktur bei Textänderungen. Verwende den bereits im Layout
vorhandenen Renderer; füge keinen zweiten `joda-content` in die Seite ein.

Prüfe besonders das Jekyll-Layout:
[`website.html`](../../_tpl/_root/docs/_layouts/website.html) verarbeitet den
Seiteninhalt direkt; [`article.html`](../../_tpl/_root/docs/_layouts/article.html)
liefert bereits H1, gegebenenfalls ein Titelbild und einen versteckten H2-Trenner.
Füge dort nicht ohne Prüfung einen zweiten H1/Hero hinzu.

## Baumstruktur steuern

| Markdown / HTML | Wirkung in JodaStyle |
| --- | --- |
| `#` oder `##` | Beginnt jeweils eine Section auf oberster Ebene; H2 ist hier kein Kind von H1. |
| `###` | Beginnt einen untergeordneten Block im aktuellen Abschnitt. |
| `####` bis `######` | Verschachtelt weitere Unterblöcke. |
| Gleiche oder niedrigere Heading-Ebene | Beginnt einen Geschwisterblock bzw. schließt tiefere Ebenen. |
| `---` | Beginnt eine unbetitelte Gruppe unter der zuletzt gesetzten Heading-Ebene; wiederholte HR bilden Geschwistergruppen. |
| `---` mit `{: .hr}` | Bleibt eine sichtbare horizontale Linie, ohne neue Gruppe. |
| `---` mit `{: .section-h2}` | Beginnt ausdrücklich einen neuen Abschnitt auf oberster Ebene, ohne sichtbare Überschrift. |

Ein einfaches `---` ist **kein allgemeiner Rücksprung nach oben**.
Nach einer H3 gehört es weiterhin unter diese H3; eine folgende tiefere
Überschrift kann innerhalb der HR-Gruppe landen. Setze für den nächsten
Hauptabschnitt ein H2 oder ausdrücklich `.section-h2`.

```markdown
## Unser Team
{: layout="use: #sec-multi-card; cols: 3"}

### Erste Person

Inhalt der ersten Karte.

### Zweite Person

Inhalt der zweiten Karte.

---
{: .section-h2 layout="use: #cta-base"}

[Kontakt aufnehmen](/kontakt)
```

Hier sind die beiden H3-Blöcke Kinder von „Unser Team“; der CTA ist dessen
Geschwister und gehört nicht zur zweiten Karte. Beispielziele und -texte
vor Übernahme durch belegte Kundenangaben ersetzen.

## Attribute richtig zuordnen

Setze die Attributzeile **ohne Leerzeile direkt unter** Heading oder HR.
Lasse vor dem HR und nach seiner Attributzeile eine Leerzeile; sonst kann
Markdown `---` als Unterstreichung einer Setext-Überschrift interpretieren.

```markdown
## Unsere Leistungen
{: layout="use: #sec-card-2col; cols: 7; order: reverse"}

> Kurze Einordnung

Inhalt des Abschnitts.
```

- `layout` wandert vom Heading auf den gesamten erzeugten Abschnitt.
  Trenne Optionen mit Semikolon; erhalte Schreibweise und Werte exakt,
  etwa `mobile_reverse: yes` und `slideshow: true`.
- Normale Heading-Klassen wie `.text-center` oder `.d-none` betreffen
  nur die Überschrift. `.sec-text-center` bzw. `.sec-d-none` betreffen
  den Abschnitt; der Renderer entfernt dort das Präfix `sec-`.
- Für einen ganzen Aside-Block an einem Heading `.sec-aside` verwenden.
  Bei einer HR-Gruppe werden normale Klassen wie `.aside` sowie
  `style` auf den Gruppen-Wrapper übertragen.
- `data-section-class="aside"`, `data-section-id="kontakt"` und
  `data-section-style="…"` am Heading adressieren den Wrapper.
  Eine normale `#id` bleibt am Heading.
- `.section-h3` ist ein Struktur-Override, kein `sec-`-Präfix:
  So kann ein H1 im vorhandenen Hero als H3-Kind eingeordnet sein.
  Erhalte solche Overrides beim Bearbeiten.
- Setze bildbezogene Attribute unmittelbar ans Bild:
  `![Beschreibung](/assets/bild.webp){: .keep}`. Eine Attributzeile
  unter dem Bildabsatz kann stattdessen den Absatz treffen.

Verwende nur die dokumentierten Optionen des konkreten Elements. Ein in
einem anderen Element vorhandenes `cols` oder `class` muss hier nicht
wirken; CSS-Werte können vom Kundentheme geerbt sein. URLs gehören in
Bild-, Link- oder Datenattribute, nicht als beliebige `layout`-Werte:
Der Layoutparser trennt an Doppelpunkt und Semikolon.

## Bestehende Kurzformen

```markdown
[input type="text" name="Name" required .mb-3]
[textarea name="Nachricht" required .mb-3]
[i .bi .bi-telephone]
```

Verwende gerade Anführungszeichen und pro Kurzform-Klasse einen eigenen
Punkt oder `class="…"`. Erhalte vorhandene Feldnamen, Werte und Hidden-Felder.
`[input …]` ist die JodaStyle-Kurzform; `#[…]`, `!!!`,
Layout-Indizes und Content-Pane-Section-Marker aus ThemeJS2 gehören nicht
in diese Syntax.

## Quellen und Prüfung

Geprüfte Rendererbasis: JodaStyle **3.2.6**, im
[ThemeJS1-Lockfile](../../package-lock.json) festgeschrieben.
Bei Kundeninstallationen deren tatsächlichen Stand prüfen.
Die Regeln folgen
[`jodasplit.ts`](https://github.com/leuffen/jodastyle/blob/52f4f0577a818a9b49f3c60c6fad307f5bc21d6b/src/processor/jodasplit.ts),
[`LayoutProcessor.ts`](https://github.com/leuffen/jodastyle/blob/52f4f0577a818a9b49f3c60c6fad307f5bc21d6b/src/processor/LayoutProcessor.ts)
und [Template-Anwendung](https://github.com/leuffen/jodastyle/blob/52f4f0577a818a9b49f3c60c6fad307f5bc21d6b/src/processor/jodastyle-commands.ts).

Prüfe nach Strukturänderungen insbesondere: passende Parent-/Child-Ebene,
richtige Bild-/Aside-Zuordnung, Inhalt nach dem letzten Kind, vorhandene
Template-IDs und sichtbare Inhalte auch bei Elementen ohne Default-Slot.

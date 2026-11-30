# Vorhandene ThemeJS1-Elemente

[Inhaltselemente](#inhaltselemente) · [Hero und Seitenrahmen](#hero-und-seitenrahmen) ·
[Markdown-Beispiele](#markdown-beispiele) · [Quellen](#quellen)

Verwende `layout="use: #name; option: wert"` an der passenden
Überschrift oder HR-Gruppe. Prüfe zuvor die
[Baum- und Attributregeln](../SKILL.md). Die folgenden 21 öffentlichen
Template-Namen sind in ThemeJS1 registriert; Kunden-Bundles können einen
älteren oder angepassten Umfang haben. Die Tabelle nennt wichtige
verbrauchte Optionen, keinen vollständigen CSS-Katalog. Angegebene
Fallbacks können vom Kundentheme überschrieben werden.

## Inhaltselemente

| Template | Erwarteter Inhalt / Zweck | Wichtige Optionen |
| --- | --- | --- |
| [`#sec-card-2col`](../../../sections/sec-card-2col/sec-card-2col.ts) | H2, optional Blockquote, Text und Bild oder Aside; zwei Spalten | `cols: 6` als Textbreite **von 12**, `order: reverse`, `mobile_reverse: yes`, `slideshow: true`, `container`, `class`, `padding`, `padding-mobile` |
| [`#sec-card-feature`](../../../sections/sec-card-feature/sec-card-feature.ts) | Bild oder `map`, Text; `.aside` bzw. Kinderblöcke im zweiten Bereich | `class`; kein belegtes `cols` |
| [`#sec-multi-card`](../../../sections/sec-multi-card/sec-multi-card.ts) | H2 für die Gruppe; direkte H3-Kinder als Karten mit Bild/Text | `cols: 3` als **Kartenanzahl pro Desktopzeile**, `aspect-ratio: 16/9` als CSS-Fallback |
| [`#sec-testimonial-ribbon`](../../../sections/sec-testimonial-ribbon/sec-testimonial-ribbon.ts) | Bild, Zitat und Quellenzeile; H2/H3 im Textbereich werden verborgen | `container`, `image-size`, `image-size-mobile`, `content-padding`, `font-size`, `section-background` |
| [`#cta-base`](../../../sections/cta-base/cta-base.ts) | Überschrift, kurzer Text, Links; Links werden als Buttons gestaltet | `container`, `padding`, `background-color` |
| [`#cta-form`](../../../sections/cta-form/cta-form.ts) | H2/Blockquote und HR-getrennte Formulargruppen | `padding`, `background-color`; kein allgemeiner Content-Slot |
| [`#e-form`](../../../elements/e-form/e-form.ts) | Formularblock innerhalb einer vorhandenen Section/HR-Gruppe | Feldattribute an `[input …]`/`[textarea …]`; keine eigenen Layout-Optionen |
| [`#image-gallery1`](../../../sections/image-gallery1/image-gallery1.ts) | Bilder als Markdown-Liste `- ![Alt](URL)` | Keine belegte `cols`-Option |
| [`#infobox`](../../../sections/infobox/infobox.ts) | H3- oder HR-Hinweisblock | `type: success`, `icon: bi-info-circle-fill`; Soft-Hintergründe für `primary`, `success`, `danger`, `warning`, `dark` |
| [`#subheader`](../../../sections/subheader/subheader.ts) | Kurzer hervorgehobener Zwischenblock | `container` (Default `container`), `background`, `padding` |
| [`#download-links`](../../../elements/download-links/download-links.ts) | Links mit optionalem Vorschaubild und fettem Titel | `class`, `link-width` (CSS-Fallback `250px`), `border-radius` |
| [`#button-group`](../../../elements/button-group/button-group.ts) | Links gruppieren; gleicher Absatz = gleiche Reihe | `gap` (CSS-Fallback `1rem`); `.btn .btn-primary` usw. an die Links |

Beim 2col-Aside gilt die Auswahlpriorität
`.aside || .aside-content || img:not(.keep)`: normalerweise wird nur
ein Treffer übernommen; `slideshow: true` hebt das Limit auf.
Für einen vollständigen H3-Aside-Block `.sec-aside` verwenden, für einen
HR-Aside `.aside`. `img.title` ist ein gesondertes oberes Titelbild.
Die Bildseite hängt auch vom Theme-CSS ab; keine feste Rechts-/Linksposition
aus dem Namen ableiten.

## Hero und Seitenrahmen

| Template | Verwendung | Wichtige Optionen / Klassen |
| --- | --- | --- |
| [`#hero-max`](../../../sections/hero-max/hero-max.ts) | Hero-Gruppe mit `img.background` und untergeordnetem `#hero-slide` | `class`, `container`, `autoheight: false`, `image-ratio`, `desktop-min-height` |
| [`#hero-slide`](../../../elements/hero-slide/hero-slide.ts) | Text-/Buttonblock im Hero; gegebenenfalls H1 mit `.section-h3` | `cols` ausdrücklich setzen, `align-self`, `justify-self`, `x-adjust`, `y-adjust`, `box-color`, `text-shadow`, `border-radius`; `.sec-box`, `.sec-glow`, `.sec-slide` am Heading |
| [`#hero-ribbon`](../../../sections/hero-ribbon/hero-ribbon.ts) | Verborgene H2, H3-Blöcke etwa für Aktuelles/Öffnungszeiten | `container` |
| [`#hero-title-small`](../../../sections/hero-title-small/hero-title-small.ts) | Kleiner Seitenkopf, häufig bereits vom `article`-Layout geliefert | `margin-top`, `margin-top-mobile`; Bild oder `.top`-Inhalt |
| [`#sec-legal-content`](../../../sections/sec-legal-content/sec-legal-content.ts) | Vorhandener Wrapper für Rechtsseiten | `margin-top` |
| [`#footer-base`](../../../sections/footer-base/footer-base.ts) | Footer-Include: H3-Inhalte als Spalten, `#minifooter` als Abschluss | `container`, `class` |
| [`#navbar-centerlogo`](../../../sections/navbar-centerlogo/navbar-centerlogo.ts) | Bestehender Frame mit `.brand`, `ul.navbar-main`, `ul.navbar-top` | `burger_text: Menü`, `container: container` |
| [`#navbar-switch2`](../../../sections/navbar-switch2/navbar-switch2.ts) | Bestehender Frame mit `.brand`, `ul.navbar-main`, `ul.navbar-top` | Keine Template-Parameter |
| [`#navbar-blox`](../../../sections/navbar-blox/navbar-blox.ts) | Älterer Frame mit `.brand`, `.nav-bar-main`, `.nav-menu` | `container`; Klassen nicht mit anderen Navbars vermischen |

Bearbeite Navbar, Footer und Rechtsseiten im bestehenden Layout/Include,
nicht als zusätzliche Inhaltssection. Die Hilfstemplates
`sec-multi-card__item` und `image-gallery1__images-image` werden intern
vom Elternelement verwendet.

## Markdown-Beispiele

Die Markdown-Beispiele gehören hinter den vorhandenen YAML-Header.
Bildpfade, Linkziele, Texte und
Formularfelder vor Übernahme mit dem Kundenbestand abgleichen; die
Beispielpfade sind keine mitgelieferten Assets. Ein
[Kartenbeispiel mit sauberem Abschnittsende](../SKILL.md#baumstruktur-steuern)
steht im Haupt-Skill.

### Zwei Spalten und Accordion

```markdown
## Unsere Leistungen
{: layout="use: #sec-card-2col; cols: 7"}

> Beratung und Behandlung

![Behandlungsraum](/assets/behandlungsraum.webp)

Beschreibung des belegten Angebots.

---
{: layout="use: accordion()" .mt-5}

### Vorbereitung

Hinweise zur Vorbereitung.

### Ablauf

Informationen zum Ablauf.

## Kontakt
{: layout="use: #cta-base"}

[Kontakt aufnehmen](/kontakt)
```

`accordion()` ist ein vorhandener JodaStyle-Renderer, kein `#template`.
Die HR-Gruppe sammelt hier die folgenden H3-Kinder; H2 beendet den Bereich.
Für eine vorhandene Karte das Muster
`<map data-map-url="{{site.data.general.map_url}}" style="--joda-use: map()"></map>`
und dessen Datenquelle erhalten.

### Galerie und Hinweis

```markdown
## Einblicke
{: layout="use: #image-gallery1"}

- ![Empfang](/assets/empfang.webp)
- ![Wartebereich](/assets/wartebereich.webp)

## Hinweise

### Bitte beachten
{: layout="use: #infobox; type: warning; icon: bi-exclamation-triangle-fill"}

Bringen Sie die bereits vereinbarten Unterlagen mit.
```

### Formulargruppen

```markdown
## Nachricht senden
{: layout="use: #cta-form"}

---

[input type="text" name="Name" required .mb-3]
[input type="email" name="E-Mail" required .mb-3]
[select type="select" name="Anliegen" data-options="Termin, Rückruf" required .mb-3]

---

[textarea name="Nachricht" required .mb-3]
[input type="checkbox" name="Datenschutz" label="Ich akzeptiere die Datenschutzbestimmungen" required .mb-3]
[input type="submit" value="Absenden" .btn .btn-primary]
```

Die beiden HR-Gruppen werden Formularspalten. Lasse eine Leerzeile zwischen
HR und Feldinhalt. Freier Text außerhalb der H2/Blockquote- und HR-Slots kann
in `#cta-form` verschwinden. Für einen einzelnen Formularblock in einer
normalen Section die HR stattdessen mit `{: layout="use: #e-form"}`
versehen. `#e-form` nicht in `#cta-form` verschachteln.

Erhalte Feldattribute wie `name`, `type`, `required`, `label`,
`placeholder`, `value`, `data-options`, `data-invalid-msg`, Hidden-Felder
sowie vorhandene Rechts-/Hinweistexte.
Beide Formtemplates verwenden das MICX-Preset `default`; die vorhandene
Kundenanbindung entscheidet über den Versand. Ein sichtbares Formular
belegt keinen funktionierenden Versand. `input()` wird durch das
Formular-CSS zur Feldaufbereitung aufgerufen.

### Download und Buttonreihe

```markdown
## Dokumente
{: layout="use: #sec-card-2col; cols: 12"}

---
{: layout="use: #download-links; link-width: 250px"}

[![Formularvorschau](/assets/formular.webp){: .keep} **Formular herunterladen**](/assets/formular.pdf)

---
{: layout="use: #button-group; gap: 1rem"}

[Kontakt](/kontakt){: .btn .btn-primary}
[Zur Startseite](/){: .btn .btn-outline-primary}
```

`.keep` muss am Vorschaubild selbst stehen, damit die übergeordnete
2col-Section es nicht als ihr Seitenbild entnimmt.

### Vorhandenen Hero bearbeiten

```markdown
---
{: .section-h2 layout="use: #hero-max"}

![Titelmotiv](/assets/titel.webp){: .background}

# Praxisname
{: .section-h3 .sec-slide .sec-box layout="use: #hero-slide; cols: 6"}

Kurze Vorstellung aus dem Projektkontext.

## Weitere Informationen
{: layout="use: #sec-card-2col; cols: 12"}

Inhalt der nächsten Section.
```

Der H1 bleibt semantisch H1, wird durch `.section-h3` aber zum Kind der
Hero-Gruppe. Verwende diese Struktur nur im passenden Seitenlayout;
`article` liefert bereits einen eigenen Kopf.

## Quellen

Geprüft gegen ThemeJS1 `e5dc6b42e69f7f58eccc867ebb505ea26bc502e9`:
[`sections/sections.ts`](../../../sections/sections.ts),
[`elements/elements.ts`](../../../elements/elements.ts), die oben
verlinkten Templates und ihre gleichnamigen `.scss`-Dateien.
Konkrete Seitenmuster:
[`kontakt-anfahrt.de.md`](../../../_tpl/pages/kontakt-anfahrt.de.md),
[`praxis-gallery.de.md`](../../../_tpl/pages/praxis-gallery.de.md),
[`index-theme-theme1.de.md`](../../../_tpl/pages/index-theme-theme1.de.md).

`_tpl/sections.def.json` und `*.def.ts` sind ergänzende Beispiele, keine
vollständige Optionsquelle. Übernimm keine dort stehenden historischen
Kundenangaben oder ungeklärten Behauptungen.

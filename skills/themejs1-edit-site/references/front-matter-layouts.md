# Front Matter, Navigation und Layout-Kette

Prüfe zuerst die tatsächlichen Dateien im Kundenprojekt. Die folgenden Pfade
sind relativ zum Kunden-Root mit `doc_root: docs`; die mitgelieferten
Referenzen liegen unter [`_tpl/_root/`](../../../_tpl/_root/).
Ältere Kundenprojekte können davon abweichen.

## Front Matter

Der YAML-Header steht zwischen zwei `---` am Dateianfang. Er steuert Jekyll
und die Liquid-Layouts unabhängig von den JodaStyle-Attributen im Markdown.
Erhalte vorhandene Schlüssel und Datentypen, insbesondere Listen, Boolean
und Nullwerte (`~`). Neue Felder nur verwenden, wenn das Kundenlayout oder
das zuständige Werkzeug sie auswertet.

| Feld | Bedeutung im vorhandenen Gerüst |
| --- | --- |
| `title` | Seitentitel; im article-/legal-Layout zugleich H1, im HTML-Head Titelbestandteil; bei fehlendem Titel verwendet der Head den Website-Titel. |
| `short_title` | Kürzerer Linktext in Navbar und Footer; sonst `title`. |
| `description` | Meta-Description, Social-Metadaten und im mitgelieferten Footer auch sichtbarer Infotext. |
| `keywords` | Meta-Keywords und article:tag; keine Rankinggarantie. |
| `type` | `website` oder `article`: beeinflusst HTML-Titel und Open-Graph-Metadaten; wählt nicht das Jekyll-Layout. |
| `section` | article:section im Head bei Nicht-Website-Seiten. |
| `layout` | Name der Jekyll-Layoutdatei ohne .html, z. B. `article`, `website` oder `legal/impressum`. |
| `image` | Optionales Bild im article-Seitenkopf; nicht automatisch Social-Preview-Bild. |
| `header` | Optionaler zusätzlicher Inhalt im article-Seitenkopf. Bestehende HTML-/Liquid-Strukturen erhalten. |
| `body_class` | Zusätzliche Klassen am body, für die betreffende Seite. |
| `lang` | Sprachkennung, z. B. `de`; HTML-Sprache, Navigationsfilter und Übersetzungszuordnung. |
| `pid` | Stabile Seitenkennung, z. B. `leistungen/diagnostik`; zusammen mit `lang` für sprachbezogene Links, alternative Sprachseiten und Pagebuilder-Link. Nicht mit der URL verwechseln. |
| `permalink` | Öffentliche Seiten-URL; bei fehlendem Wert gelten Jekyll-/Projektregeln. Änderungen können vorhandene Links brechen. |
| `ptags` | Liste von Seiten-Tags für Navigationsgruppen und andere gefilterte Linklisten. Siehe unten. |
| `order` | Numerische Sortierung der Links innerhalb ihrer Gruppe (aufsteigend). |
| `has_subnav` | Bei Boolean `true` rendert das Navbar-Include ein Untermenü; Zuordnung über pid-Präfix und subnav-Tag. |
| `nav_icon` | CSS-Klasse des Navigationsicons (z. B. `bi bi-phone`); nicht mit dem historischen Feld `icon` gleichsetzen. |
| `navi_name` | Optionaler Linktext in tag-link-list.html, sonst title. |
| `published` | Jekyll-Publikationsstatus; false ist nicht bloß ein Navigationsfilter. |

`icon`, `skipHead`, `seoScore` und `availLangs` kommen in alten
Vorlagen vor, werden aber von der geprüften Standard-Layout-Kette nicht
als Steuerfelder ausgewertet. Erhalte sie; prüfe Kundenanpassungen und
Pagebuilder, bevor du ihnen eine Wirkung zuschreibst.

`_shiller_tags`, `_shiller_target_pid`, `_shiller_template`,
`_schiller_template` und die beiden Schreibweisen
`_shiller_instructions` / `_schiller_instructions` sind
Vorlagen-/Bearbeitungsmetadaten, keine Navigations-Tags. Beachte vorhandene
Anweisungen; ein Boolean `false` bei instructions kennzeichnet in den
Vorlagen Dateien, die nicht automatisch redaktionell überarbeitet werden
sollen. Metadaten nicht umbenennen oder ohne Prüfung neu setzen.

## ptags und Navigation

[navbar.html](../../../_tpl/_root/docs/_includes/el/navbar.html) und
[tag-link-list.html](../../../_tpl/_root/docs/_includes/el/tag-link-list.html)
filtern `site.pages` nach `lang: page.lang` und dem angeforderten
`ptag`, dann nach `order` aufsteigend sortiert. Ein Tag ist nur wirksam,
wenn ein Include oder Kundenlayout ihn tatsächlich abfragt.

| Tag | Wirkung |
| --- | --- |
| `nav` | Hauptnavigation im mitgelieferten Navbar-Layout. |
| `subnav` | Untermenü: Der Elternlink hat `has_subnav: true`; Kind und Elternlink müssen denselben ersten pid-Pfadabschnitt haben. |
| `footernav` | Linkliste im mitgelieferten Footer; dieser sucht zunächst deutsche Seiten und löst den Link per pid in der aktuellen Sprache auf. |
| `mininav` | Historischer Tag in Rechtsseiten; im aktuellen Standard-minifooter nicht ausgewertet. Nur bei vorhandenem Verbraucher wirksam. |
| Weitere Tags | Frei nutzbar für vorhandene kundenspezifische Filter; z. B. `leistungen` nur wenn ein entsprechendes Include aktiviert ist. |

```yaml
---
title: Unsere Leistungen
short_title: Leistungen
lang: de
pid: leistungen/uebersicht
permalink: /leistungen
layout: article
type: article
order: 20
ptags:
  - nav
has_subnav: true
published: true
---
```

Eine untergeordnete Seite kann z. B. `pid: leistungen/diagnostik`,
`ptags: [subnav]` und `order: 10` haben. Gleiche pid-Werte in
verschiedenen Sprachen sind für Übersetzungen vorgesehen; pro Sprache
eindeutig halten. Eine Seite mit `ptags: []` (oder bestehendem Nullwert)
hat keine Tag-Zuordnung, bleibt bei Veröffentlichung aber über ihre URL
erreichbar. Bei reiner Textbearbeitung Navigation unverändert lassen.

Interne mehrsprachige Links können über das vorhandene
[do/link.html](../../../_tpl/_root/docs/_includes/do/link.html) aufgelöst
werden: `{% include do/link.html pid="pages/kontakt-anfahrt" %}`.
Prüfe die tatsächliche pid und Sprachversion; bei fehlender Übersetzung
liefert das Standard-Include einen JavaScript-Hinweis statt eines Zielpfads.

## Wo Layout-Änderungen hingehören

Die Layout-Kette wird vom inneren zum äußeren Layout über dessen eigenes
Front Matter aufgelöst:

```text
article / website / legal (legal/impressum -> legal)
  -> 3_3_1_content -> 3_3_main -> 3_2_footer
  -> 3_1_navbar -> 2_script -> 1_body -> 0_blanc
```

| Gewünschte Änderung | Kundenquelle (Standard) |
| --- | --- |
| Text, Karten, Bild, CTA, Akkordeon einer Seite | Markdown unter docs/, bestehendes JodaStyle-layout-Attribut; [JodaStyle-Skill](../../themejs1-jodastyle/SKILL.md). |
| Seitenkopf / Titelbild einer einzelnen Artikelseite | Front Matter title/image/header; article.html nur bei beauftragter gemeinsamer Änderung. |
| Standard-Artikelkopf, Seitenrahmen für Website oder Rechtsseiten | docs/_layouts/article.html, website.html, legal.html bzw. legal/impressum.html |
| Menüeinträge / Reihenfolge | ptags, order, short_title, nav_icon der betreffenden Seite. |
| Navbar, Logo, Topbar, mobile Navigation | docs/_layouts/3_1_navbar.html und docs/_includes/el/navbar.html; tatsächliche Komponenten und Datenquellen prüfen. |
| Footer-Aufbau / Linkliste | docs/_layouts/3_2_footer.html, docs/_includes/footer.md und minifooter.md; footernav-Tags für Links. |
| Wiederkehrender Inhalt vor dem Seiteninhalt | docs/_includes/global.md, eingebunden über 3_3_1_content.html; im Standard leer. |
| Gemeinsamer main-Wrapper | docs/_layouts/3_3_main.html |
| Globale Body-Klassen, Renderer und Responsive-Wrapper | docs/_layouts/1_body.html |
| Head, SEO-Ausgabe, Canonical, hreflang, globale Assets | docs/_layouts/0_blanc.html |
| Globale Script-/Template-Einbindung | docs/_layouts/2_script.html (auch site.elements), src/index.ts und src/index_embed.ts |
| Adresse, Telefon, Buchungslink, Stammdaten | docs/_data/general.yml, für Öffnungszeiten docs/_data/openhours.yml; bestehende Includes erhalten. |
| Farben, Schrift, Theme-Auswahl, SCSS | src/_variables.scss (primary/accent), src/style_custom.scss (Font, Variablen, Theme-Imports); vorhandene src/style.scss, style_late.scss, style_embed.scss entsprechend ihrer Einbindung prüfen. |

Der [Webpack-Einstieg](../../../_tpl/_root/webpack.config.js) kompiliert
die Quellen aus src/ in docs/assets/dist/ und docs/_includes/dist/.
Keine erzeugten Bundles oder node_modules als primäre Bearbeitungsstelle
verwenden. Bei Styles den tatsächlich geladenen Theme-Import sowie die
Reihenfolge der Variablen und SCSS-Imports erhalten. Nur beauftragte
globale Änderungen vornehmen und ihre Wirkung auf alle betroffenen
Seitentypen prüfen.

Für Jekyll-Defaults und Collections gilt die Kundenkonfiguration
docs/_config.yml; nach Änderungen daran den Jekyll-Prozess neu starten.
Keine Layout-Migration auf ThemeJS2. Responsive bleibt versions- und
layoutabhängig; siehe
[Responsive (?)](../../themejs1-jodastyle/references/responsive.md).

## Quellen

- [Layouts des ThemeJS1-Gerüsts](../../../_tpl/_root/docs/_layouts)
- [Includes](../../../_tpl/_root/docs/_includes), insbesondere
  [Footer](../../../_tpl/_root/docs/_includes/footer.md),
  [Sprachauswahl](../../../_tpl/_root/docs/_includes/el/lang-chooser-list.html)
  und [Pagebuilder-Link](../../../_tpl/_root/docs/_includes/el/pagebuilder-link.html)
- [Jekyll-Konfiguration](../../../_tpl/_root/docs/_config.yml),
  [SCSS-Quellen](../../../_tpl/_root/src)
- [Seitenvorlagen](../../../_tpl/pages), [Leistungen](../../../_tpl/leistungen),
  [Rechtsseiten](../../../_tpl/legal), [Service](../../../_tpl/service)

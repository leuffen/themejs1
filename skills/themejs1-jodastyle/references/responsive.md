# Responsive (?) — im Kundenprojekt prüfen

Das Fragezeichen kennzeichnet eine **ungeprüfte Verfügbarkeit**, kein
Syntaxzeichen, das in Klassen oder Markdown eingefügt wird.
ThemeJS1 allein beweist nicht, dass TrunkJS Responsive in einer konkreten
Kundenseite läuft.

## Aktivierung und Version feststellen

1. Verfolge das Front-Matter-`layout` durch die tatsächlichen
   `docs/_layouts/` und Includes des Kunden. Prüfe, ob
   `<tj-responsive>` den betroffenen Inhalt umschließt.
2. Prüfe den geladenen JavaScript-Einstieg und dessen Import bzw. Bundle:
   `@trunkjs/responsive` muss tatsächlich registriert werden. Eine
   Dependency in `package.json` allein genügt nicht.
3. Ermittle die installierte Version aus Lockfile/Installation und prüfe
   genau die gewünschte Syntax in dieser Version. Ein Semver-Bereich oder
   die neueste Online-Dokumentation belegt nicht den ausgelieferten Stand.
4. Bei vorhandener Vorschau auch die Registrierung
   `customElements.get('tj-responsive')`, den Wrapper und das Verhalten
   an schmalen/breiten Viewports prüfen. Auch nach JodaStyle-Rendering
   und einem Größenwechsel kontrollieren.

Im geprüften ThemeJS1-Stand importiert [`index.ts`](../../../index.ts)
das Modul; [`1_body.html`](../../../_tpl/_root/docs/_layouts/1_body.html)
enthält den Wrapper. [`package.json`](../../../package.json) nennt
`^1.0.6`, das [Lockfile](../../../package-lock.json) fixiert **1.0.6**.
Kopierte Kundenlayouts und ältere Bundles müssen damit nicht übereinstimmen.

## TrunkJS-Syntax — nur nach bestätigter Aktivierung

In **1.0.6** sind einzelne Breakpoint-Klassen und `style-{breakpoint}`
implementiert. Die Grenzen sind unten inklusiv und oben exklusiv:

| Beispiel | Wirkung |
| --- | --- |
| `-md:d-none` | `d-none` unter `md` |
| `md:d-block` oder `md-:d-block` | `d-block` ab `md` |
| `md-xl:d-block` | `d-block` ab `md`, unter `xl` |
| `style-md="font-size: 1.25rem"` | Eigenschaft ab `md`; spätere Breakpoints überschreiben nur ihre eigenen Eigenschaften |

```markdown
Kurzer Hinweis.
{: class="-md:d-none md:d-block"}

Gut lesbarer Absatz.
{: style="font-size: 1rem" style-md="font-size: 1.25rem"}
```

Standardgrenzen: `sm 576`, `md 768`, `lg 992`, `xl 1200`,
`xxl 1400` Pixel; Kundenkonfiguration prüfen. Die angesprochenen CSS-Klassen
müssen ebenfalls vorhanden sein.

**Nicht für 1.0.6 übernehmen:** Mehrklassen-Tokens wie
`lg:card.shadow-lg`, Ketten wie `d-none:md:d-block:xl:d-flex` oder
Arbitrary Values wie `width-[50%]`. Die ersten beiden benötigen eine
separat nachgewiesene neuere Implementierung; Arbitrary Values wurden laut
[Changelog](https://github.com/trunkjs/trunkjs-monorepo/blob/d49a1d762f1a6885f9a555916eb7da2434e0e136/packages/responsive/CHANGELOG.md)
in **1.0.11** ergänzt. Kein Paketupgrade nur zur Inhaltsbearbeitung auslösen.

## Vorhandenes JodaResponsive erhalten

`class="dauerhaft :: mobile-klassen :lg: desktop-klassen"` gehört zum
älteren **JodaResponsive**. Die Klassen vor `::` bleiben erhalten; ab einem
Breakpoint ersetzt dessen Gruppe die vorige responsive Gruppe. Das
beweist keine TrunkJS-Aktivierung.

Übernimm bestehende JodaResponsive-Ausdrücke bei Textänderungen unverändert.
Mische die beiden Dialekte nicht ungeprüft auf demselben Element:
JodaResponsive speichert `data-class-orig` und schreibt bei Größenwechseln
das Klassenattribut neu. Bei fehlender oder unklarer TrunkJS-Aktivierung
vorhandene Theme-/Bootstrap-Mechanismen nutzen und den Status als
**„Responsive (?) — nicht bestätigt“** benennen.

Quellen für 1.0.6:
[Klassenlogik](https://github.com/trunkjs/trunkjs-monorepo/blob/responsive@1.0.6/packages/responsive/src/lib/class-adjust-manager.ts),
[Style-Logik](https://github.com/trunkjs/trunkjs-monorepo/blob/responsive@1.0.6/packages/responsive/src/lib/style-adjust-manager.ts).
Legacy:
[`jodaresponsive.ts`](https://github.com/leuffen/jodastyle/blob/52f4f0577a818a9b49f3c60c6fad307f5bc21d6b/src/processor/jodaresponsive.ts).

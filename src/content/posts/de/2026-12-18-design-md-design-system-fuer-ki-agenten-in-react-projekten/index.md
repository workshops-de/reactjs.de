---
title: "DESIGN.md: Dein Design-System als Markdown für KI-Agenten in React-Projekten"
description: "Google hat mit DESIGN.md ein offenes Format veröffentlicht, das Coding-Agenten dein Design-System erklärt. So nutzt du es in React-Projekten mit Tailwind CSS – inklusive Linting, Kontrast-Checks und Token-Export."
author: "Robin Böhm"
published_at: 2026-12-18T13:00:00.000Z
categories: "react tailwind design-system ki frontend"
header_image: "./header.jpg"
---

**TL;DR:** KI-Coding-Agenten bauen schnell React-Komponenten – aber oft im generischen Einheitslook, der nichts mit deinem Design-System zu tun hat. DESIGN.md ist ein offenes Format von Google Labs, das Design-Tokens (Farben, Typografie, Abstände, Komponenten) als YAML mit erklärendem Markdown kombiniert. Du legst die Datei ins Repository, und Agenten bekommen exakte Werte plus die Begründung dahinter. Ein CLI prüft die Datei inklusive WCAG-Kontrasten und exportiert die Tokens direkt als Tailwind-v4-Theme.

Wer mit Claude Code, Cursor, Copilot oder anderen Agenten React-Oberflächen generieren lässt, kennt das Muster: Die Komponente funktioniert, sieht aber aus wie jede andere KI-generierte UI. Lila Verläufe, abgerundete Karten, zufällige Grautöne. Der Agent kennt dein Design-System schlicht nicht – oder nur in Form von verstreuten Tailwind-Klassen, aus denen er raten muss, welcher Blauton für Buttons gedacht ist und welcher für Links.

Genau dieses Problem adressiert DESIGN.md. Google Labs hat das Format im April 2026 zusammen mit seinem Design-Tool Stitch vorgestellt und die Spezifikation als Open Source veröffentlicht – ausdrücklich nicht nur für Stitch, sondern für jedes Tool und jeden Agenten.

[[cta:training-top]]

## Die wichtigsten Punkte

- 📅 **Veröffentlicht**: April 2026 von Google Labs, Spezifikation im Status `alpha`
- 📄 **Format**: YAML-Design-Tokens + Markdown-Begründungen in einer Datei
- 🔧 **CLI**: `npx @google/design.md` mit `lint`, `diff`, `export` und `spec`
- 🎨 **Tailwind-Export**: `css-tailwind` erzeugt einen `@theme`-Block für Tailwind v4
- ♿ **Barrierefreiheit**: Linter prüft Kontrastverhältnisse nach WCAG AA (4.5:1)
- 📜 **Lizenz**: Apache-2.0

## Warum Agenten mehr als Tokens brauchen

Design-Tokens gibt es in vielen React-Projekten längst: als Tailwind-Theme, als CSS Custom Properties oder als JSON nach dem W3C-Design-Tokens-Format. Für einen Menschen im Team sind sie oft selbsterklärend, weil der Kontext aus Meetings, Figma-Dateien und Code-Reviews kommt. Ein Agent sieht dagegen nur Werte wie `#0EA5E9` – und weiß nicht, ob das die Farbe für primäre Aktionen, für Links oder nur für Illustrationen ist.

DESIGN.md trennt deshalb zwei Ebenen:

1. **Tokens** sind die verbindlichen, maschinenlesbaren Werte.
2. **Prosa** erklärt, warum diese Werte existieren und wie sie eingesetzt werden sollen.

Die Spezifikation formuliert es so: Tokens geben Agenten exakte Werte, die Prosa sagt ihnen, *warum* es diese Werte gibt. Das ist genau die Information, die einem Agenten sonst fehlt.

## Aufbau einer DESIGN.md

Eine DESIGN.md beginnt mit YAML-Front-Matter für die Tokens, gefolgt von Markdown-Abschnitten. Alternativ dürfen die Tokens auch als `yaml`-Codeblöcke innerhalb der jeweiligen Abschnitte stehen. Ein Beispiel für ein fiktives Kursportal:

```markdown
---
version: alpha
name: Kursportal
description: Design-System für die Lernplattform – klar, freundlich, technisch.
colors:
  primary: "#0F172A"
  secondary: "#475569"
  accent: "#0369A1"
  surface: "#F8FAFC"
  on-accent: "#FFFFFF"
typography:
  h1:
    fontFamily: Inter
    fontSize: 2.5rem
    fontWeight: 700
    lineHeight: 1.2
  body-md:
    fontFamily: Inter
    fontSize: 1rem
    lineHeight: 1.6
  code:
    fontFamily: JetBrains Mono
    fontSize: 0.875rem
rounded:
  sm: 4px
  md: 8px
  full: 9999px
spacing:
  xs: 4px
  sm: 8px
  md: 16px
  lg: 32px
components:
  button-primary:
    backgroundColor: "{colors.accent}"
    textColor: "{colors.on-accent}"
    rounded: "{rounded.md}"
    padding: 12px
  button-primary-hover:
    backgroundColor: "{colors.primary}"
    textColor: "{colors.on-accent}"
---

## Overview

Sachlich und zugänglich. Die Oberfläche soll wie eine gute technische
Dokumentation wirken: viel Weißraum, klare Hierarchie, keine Dekoration
ohne Funktion.

## Colors

- **Primary (#0F172A):** Fast-Schwarz für Headlines und Fließtext.
- **Secondary (#475569):** Für Metadaten, Bildunterschriften und Rahmen.
- **Accent (#0369A1):** Ausschließlich für Interaktion – Buttons, Links,
  Fokus-Zustände. Nie für reine Dekoration verwenden.
- **Surface (#F8FAFC):** Hintergrund für Seiten und Karten.

## Typography

Inter für alle UI-Texte, JetBrains Mono nur für Code. Maximal drei
Schriftgrößen pro Ansicht.

## Components

Primäre Buttons nur einmal pro Ansicht. Für sekundäre Aktionen
Text-Buttons in Accent-Farbe verwenden.

## Do's and Don'ts

- Keine Farbverläufe und keine Schlagschatten auf Karten.
- Icons immer mit sichtbarem Text-Label kombinieren.
```

### Die Token-Typen

Die Spezifikation definiert eine überschaubare Menge an Token-Typen:

| Typ | Format | Beispiel |
|---|---|---|
| Color | jede CSS-Farbe | `"#1A1C1E"`, `"oklch(62% 0.18 250)"` |
| Dimension | Zahl + `px`, `em` oder `rem` | `48px`, `-0.02em` |
| Duration | Zahl + `ms` | `100ms` |
| Token-Referenz | `{pfad.zum.token}` | `{colors.accent}` |
| Typography | Objekt mit `fontFamily`, `fontSize`, `fontWeight`, `lineHeight` … | siehe oben |
| Motion | Objekt mit `duration`, `delay`, `timingFunction` | `timingFunction: ease-out` |

Gruppen dürfen verschachtelt werden, etwa für Light- und Dark-Mode. Referenziert werden sie über Punkt-Pfade wie `{colors.light.surface}`.

### Abschnitte und Reihenfolge

Alle Abschnitte sind optional, müssen aber – wenn vorhanden – in einer festen Reihenfolge stehen: Overview, Colors, Typography, Layout, Elevation & Depth, Shapes, Motion & Micro-interaction, Voice & Content Strategy, Components sowie Do's and Don'ts. Unbekannte Überschriften sind erlaubt und bleiben erhalten. Doppelte Überschriften oder doppelte YAML-Schlüssel führen dagegen zu einem Fehler.

### Komponenten mit Varianten

Unter `components` beschreibst du Komponenten über eine feste Menge an Eigenschaften: `backgroundColor`, `textColor`, `typography`, `rounded`, `padding`, `size`, `height` und `width`. Zustände wie Hover oder Pressed werden als eigene Einträge mit verwandtem Namen angelegt – im Beispiel `button-primary-hover`.

Für React-Projekte besonders interessant: Im Components-Abschnitt kannst du per `@<pfad>` auf externe Dateien verweisen. So zeigt die DESIGN.md direkt auf die Referenz-Implementierung:

```markdown
## Components

Der primäre Button ist in `@src/components/ui/Button.tsx` implementiert.
Neue Buttons immer über diese Komponente bauen, nie mit eigenen Klassen.
```

## Das CLI: Linten, Vergleichen, Exportieren

Zur Spezifikation gehört das npm-Paket `@google/design.md`. Alle Befehle laufen über `npx` und geben strukturiertes JSON aus – ideal für CI-Pipelines und für Agenten, die auf die Ergebnisse reagieren sollen.

### Lint: Struktur und Kontraste prüfen

```bash
npx @google/design.md lint DESIGN.md
```

Der Linter prüft elf Regeln. Die wichtigsten:

- **`broken-ref`** (Fehler): Token-Referenzen wie `{colors.acent}`, die ins Leere zeigen, sowie kaputte `@`-Dateiverweise.
- **`contrast-ratio`** (Warnung): Text- und Hintergrundfarbe einer Komponente unterschreiten das WCAG-AA-Minimum von 4.5:1.
- **`missing-primary`**, **`orphaned-tokens`**, **`section-order`** (Warnungen): fehlende Primärfarbe, ungenutzte Tokens, falsche Reihenfolge der Abschnitte.

Bei Fehlern endet der Befehl mit Exit-Code 1 und lässt sich damit direkt als CI-Check nutzen.

### Diff: Regressionen im Design-System erkennen

```bash
npx @google/design.md diff DESIGN.md DESIGN-v2.md
```

Der Diff zeigt, welche Tokens hinzugekommen, entfernt oder geändert wurden, und meldet `"regression": true`, wenn die neue Version mehr Fehler oder Warnungen enthält. In einem Pull-Request-Check bekommst du so sofort mit, wenn jemand eine Farbe so ändert, dass Kontraste nicht mehr passen.

### Export: Tokens nach Tailwind übertragen

Hier wird es für React-Projekte richtig praktisch. Das CLI exportiert die Tokens in mehrere Formate:

| Format | Ergebnis | Einsatz |
|---|---|---|
| `css-tailwind` | `@theme`-Block mit CSS Custom Properties | Tailwind CSS v4 |
| `json-tailwind` (Alias `tailwind`) | `theme.extend`-Objekt | Tailwind CSS v3 (`tailwind.config.js`) |
| `dtcg` | `tokens.json` im W3C-Format | Style Dictionary & andere Token-Tools |

Für ein Vite-React-Projekt mit Tailwind v4 erzeugst du so eine Theme-Datei:

```bash
npx @google/design.md export --format css-tailwind DESIGN.md > src/styles/theme.css
```

Die erzeugte Datei bindest du in deine zentrale CSS-Datei ein:

```css
/* src/index.css */
@import "tailwindcss";
@import "./styles/theme.css";
```

Damit ist die DESIGN.md die Single Source of Truth: Agenten lesen sie als Kontext, und dein Tailwind-Theme wird daraus generiert. Ändert sich eine Farbe, änderst du sie an genau einer Stelle. Prüfe nach dem ersten Export kurz, welche Variablennamen das CLI erzeugt, damit du in deinen Komponenten die passenden Utility-Klassen verwendest.

### Spec: Format-Wissen in den Prompt bringen

```bash
npx @google/design.md spec --rules
```

Der Befehl gibt die Spezifikation inklusive Linter-Regeln aus. Das ist nützlich, wenn ein Agent selbst eine DESIGN.md erstellen oder erweitern soll und das Format noch nicht kennt.

## DESIGN.md im React-Workflow mit Coding-Agenten

So sieht ein praxistauglicher Ablauf aus:

### 1. Datei ins Repository-Root legen

Lege die `DESIGN.md` neben `package.json` und `README.md`. Viele Agenten lesen Markdown-Dateien im Root ohnehin, wenn sie das Projekt erkunden.

### 2. In den Agenten-Instruktionen verankern

Sicherer ist ein expliziter Hinweis in der Instruktionsdatei deines Agenten – etwa `CLAUDE.md`, `AGENTS.md` oder `.github/copilot-instructions.md`:

```markdown
## UI-Entwicklung

- Lies vor jeder UI-Änderung die `DESIGN.md` im Projekt-Root.
- Verwende ausschließlich Farben, Abstände und Radien aus dem Tailwind-Theme,
  keine Arbitrary Values wie `bg-[#123456]`.
- Neue Komponenten orientieren sich an den Referenzen im Components-Abschnitt.
- Nach Änderungen an der DESIGN.md: `npm run design:check` ausführen.
```

### 3. Scripts und CI einrichten

```json
// package.json
{
  "scripts": {
    "design:check": "designmd lint DESIGN.md",
    "design:theme": "designmd export --format css-tailwind DESIGN.md > src/styles/theme.css"
  },
  "devDependencies": {
    "@google/design.md": "<aktuelle Version>"
  }
}
```

Mit dem Paket als `devDependency` hängt deine Pipeline nicht davon ab, was `npx` gerade herunterlädt. Da die Spezifikation noch im Status `alpha` ist, solltest du die Version bewusst pinnen und Updates gezielt einspielen.

### 4. Ergebnisse reviewen

Der Agent generiert jetzt Komponenten, die sich an Token und Regeln halten. Im Code-Review lohnt sich ein Blick auf zwei Dinge: Tauchen trotzdem Arbitrary Values auf? Und hält sich der Agent an die Do's and Don'ts? Beides lässt sich zusätzlich mit ESLint-Regeln für Tailwind-Klassen absichern.

## Einordnung: Was DESIGN.md (noch) nicht ist

DESIGN.md ersetzt weder Figma noch eine Komponentenbibliothek wie shadcn/ui oder Radix. Es ist eine Beschreibungsschicht, die zwischen Design-Entscheidungen und Code vermittelt. Ein paar Punkte solltest du im Hinterkopf behalten:

- **Alpha-Status**: Das Format kann sich noch ändern. Plane ein, die Datei bei neuen Versionen anzupassen.
- **Kein React-spezifisches Tooling**: Die Spezifikation ist framework-agnostisch. Die Brücke zu React schlägst du über Tailwind-Export und Datei-Referenzen selbst.
- **Qualität hängt vom Agenten ab**: Wie konsequent ein Agent die Regeln umsetzt, liegt am Modell und an deinen Instruktionen. DESIGN.md liefert den Kontext, nicht die Garantie.

Trotzdem: Der Ansatz ist überzeugend, weil er zwei Probleme gleichzeitig löst. Das Team bekommt eine lesbare, versionierte Dokumentation des Design-Systems direkt im Repository. Und Agenten bekommen genau die Informationen, die ihnen bisher gefehlt haben.

## Fazit

Wenn du KI-Agenten für UI-Arbeit in React-Projekten einsetzt, ist DESIGN.md einer der günstigsten Hebel für bessere Ergebnisse. Eine Datei, eine halbe Stunde Arbeit – und die generierten Komponenten sehen nach deinem Produkt aus statt nach Standard-KI-Look. Dazu bekommst du Kontrast-Checks und einen Tailwind-Export, die auch ganz ohne Agenten nützlich sind.

Der beste Einstieg: Nimm dein bestehendes Tailwind-Theme, übertrage Farben, Typografie und Abstände in eine DESIGN.md und schreib zu jeder Farbe einen Satz, wofür sie gedacht ist. Genau dieser Satz macht den Unterschied.

[[cta:training-bottom]]

## Quellen & Weiterführende Links

- 📰 [Google Blog: DESIGN.md in Stitch](https://blog.google/innovation-and-ai/models-and-research/google-labs/stitch-design-md/)
- 💻 [google-labs-code/design.md auf GitHub](https://github.com/google-labs-code/design.md)
- 📚 [DESIGN.md-Spezifikation](https://github.com/google-labs-code/design.md/blob/main/docs/spec.md)
- 📚 [Tailwind CSS: Theme-Variablen](https://tailwindcss.com/docs/theme)
- 🎓 **Workshops & Kurse**:
  - [React & TypeScript – Komponenten, Reaktivität & Schnittstellen](https://workshops.de/seminare-schulungen-kurse/react-typescript) — Saubere Komponenten-Architektur als Basis für jedes Design-System
  - [React: Modul 2 – Architektur & Qualität](https://workshops.de/seminare-schulungen-kurse/react-advanced) — Komponentenbibliotheken und Qualitätssicherung in größeren React-Projekten

---
title: "TypeScript 7 in React-Projekten: So gelingt der Umstieg auf den Go-Compiler"
description: "TypeScript 7.0 ist der native Go-Port mit 8–12x schnelleren Builds. Wir zeigen, wie du React-Projekte mit Vite oder Next.js über TypeScript 6.0 sauber migrierst – inklusive tsconfig, Tooling und Stolperfallen."
author: "Robin Böhm"
published_at: 2026-12-18T09:00:00.000Z
categories: "react typescript javascript tooling"
header_image: "./header.jpg"
---

**TL;DR:** Seit Juli 2026 ist TypeScript 7.0 stabil – der in Go neu geschriebene Compiler baut Projekte laut Microsoft 8- bis 12-mal schneller. Für React-Teams heißt das: deutlich kürzere Typechecks in CI und ein schnellerer Editor. Der Weg dorthin führt über TypeScript 6.0, das neue Defaults setzt (`strict`, `types: []`, `rootDir`) und alte Optionen wie `baseUrl` oder `moduleResolution: "node"` abkündigt. Wer seine `tsconfig` einmal aufräumt, kann in den meisten Vite- und Next.js-Projekten direkt umsteigen.

Lange Typechecks gehören in großen React-Codebases zum Alltag: `tsc --noEmit` läuft in der CI-Pipeline minutenlang, und im Editor dauert es nach dem Öffnen einer Datei spürbar, bis die ersten Fehler auftauchen. Genau hier setzt TypeScript 7 an. Statt einer neuen Sprachversion mit vielen Features bekommst du denselben Type-Checker – nur nativ kompiliert und parallelisiert.

[[cta:training-top]]

## Die wichtigsten Punkte

- 📅 **Releases**: TypeScript 6.0 am 23. März 2026, TypeScript 7.0 am 8. Juli 2026
- 🚀 **Performance**: 8–12x schnellere Full Builds, 6–26 % weniger Speicher in den Benchmarks von Microsoft
- 🧭 **Migrationspfad**: Erst auf 6.0, Deprecation-Warnungen beheben, dann auf 7.0
- ⚙️ **Neue Defaults**: `strict: true`, `module: esnext`, `types: []`, `rootDir: "./"`
- ⚠️ **Einschränkung**: TypeScript 7.0 hat noch keine programmatische API – Tools wie typescript-eslint brauchen vorerst 6.0 parallel

## Warum TypeScript 7 für React-Teams relevant ist

TypeScript 7 ist ein Port des bestehenden Compilers nach Go. Der Compiler nutzt Shared-Memory-Multithreading und kann mehrere Type-Checker parallel laufen lassen. Microsoft hat die neue Version an realen Open-Source-Projekten gemessen – darunter auch zwei React-lastige Codebases:

| Projekt | TypeScript 6 | TypeScript 7 | Faktor |
|---|---|---|---|
| VS Code | 125,7 s | 10,6 s | 11,9x |
| Sentry | 139,8 s | 15,7 s | 8,9x |
| Bluesky | 24,3 s | 2,8 s | 8,7x |
| Playwright | 12,8 s | 1,47 s | 8,7x |
| tldraw | 11,2 s | 1,46 s | 7,7x |

Sentry (React-Frontend) und tldraw (React-basierter Whiteboard-Editor) zeigen gut, was du in einer typischen React-Codebase erwarten kannst. Mit `--checkers 8` gehen die Zahlen noch einmal deutlich nach unten. Auch im Editor merkst du den Unterschied: Im VS-Code-Repository sinkt die Zeit bis zum ersten Fehler nach dem Öffnen einer Datei von etwa 17,5 auf unter 1,3 Sekunden.

Wichtig für die Einordnung: Vite und Next.js transpilieren TypeScript ohnehin nicht mit `tsc`, sondern mit eigenen Tools (esbuild, Oxc, SWC). Dein Dev-Server wird durch TypeScript 7 also nicht schneller. Profitieren wirst du überall dort, wo echte Typprüfung passiert: im Editor, in `tsc --noEmit`, in Pre-Commit-Hooks und in der CI.

## Schritt 1: Auf TypeScript 6.0 aktualisieren

TypeScript 6.0 ist bewusst als Brücke zwischen 5.9 und 7.0 gedacht. Es ist das letzte Release auf Basis der alten JavaScript-Codebasis und warnt dich vor allem, was in 7.0 nicht mehr funktioniert. Microsoft formuliert es so: Code, der unter 6.0 sauber kompiliert (ohne `ignoreDeprecations` und mit `stableTypeOrdering`), sollte unter 7.0 identisch kompilieren.

```bash
npm install -D typescript@^6
npx tsc --noEmit
```

Die meisten Fehler nach dem Update fallen in zwei Kategorien.

### Fehlende globale Typen: `types` ist jetzt leer

Bisher hat TypeScript automatisch alle Pakete unter `node_modules/@types` eingebunden. Seit 6.0 ist der Default `"types": []`. Fehlermeldungen wie `Cannot find name 'process'` oder `Cannot find name 'describe'` sind das typische Symptom.

Für ein Vite-React-Projekt mit Vitest sieht eine sinnvolle Konfiguration so aus:

```json
// tsconfig.app.json
{
  "compilerOptions": {
    "types": ["vite/client"]
  }
}
```

```json
// tsconfig.node.json bzw. für Test-Dateien
{
  "compilerOptions": {
    "types": ["node", "vitest/globals"]
  }
}
```

Wenn du schnell wieder einen lauffähigen Stand brauchst, stellt `"types": ["*"]` das alte Verhalten wieder her. Langfristig lohnt sich die explizite Liste: Microsoft berichtet von 20–50 % kürzeren Build-Zeiten in einigen Projekten, allein weil weniger Typdefinitionen geladen werden.

### `baseUrl` ist abgekündigt

Viele React-Projekte nutzen Pfad-Aliase wie `@/components/Button`. Klassisch wurde dafür `baseUrl` mit `paths` kombiniert. `baseUrl` ist in 6.0 abgekündigt und in 7.0 ein Fehler. Die Lösung: `baseUrl` entfernen und die `paths` relativ zur `tsconfig` schreiben.

```json
// Vorher
{
  "compilerOptions": {
    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"]
    }
  }
}
```

```json
// Nachher
{
  "compilerOptions": {
    "paths": {
      "@/*": ["./src/*"]
    }
  }
}
```

Hat dein Projekt `baseUrl` als Lookup-Root genutzt (also Imports wie `import Button from "components/Button"` ohne Alias), hilft ein Catch-all-Eintrag `"*": ["./src/*"]`. Noch besser ist es, langfristig auf einen klaren Alias oder auf Node-Subpath-Imports umzusteigen. Die werden in 6.0 jetzt auch in der Form `"#/*"` unterstützt – mit `moduleResolution: "bundler"` also auch in Vite-Projekten:

```json
// package.json
{
  "imports": {
    "#/*": "./src/*"
  }
}
```

```tsx
import { Button } from "#/components/Button";
```

Wichtig: Der Bundler muss den Alias ebenfalls kennen. Vite löst Subpath-Imports aus der `package.json` nativ auf, für `paths`-Aliase brauchst du weiterhin `resolve.alias` oder ein Plugin wie `vite-tsconfig-paths`.

Für das Umstellen von `baseUrl` und `rootDir` gibt es das experimentelle Tool `ts5to6`, das diese beiden Anpassungen automatisch vornimmt.

## Schritt 2: Die tsconfig für React aufräumen

Neben `types` und `baseUrl` hat 6.0 weitere Optionen abgekündigt, die in 7.0 zu harten Fehlern werden. Für React-Projekte sind vor allem diese relevant:

| Option | Status | Was du tun solltest |
|---|---|---|
| `moduleResolution: "node"` / `"node10"` | Fehler in 7.0 | `"bundler"` für Vite/Next.js, `"nodenext"` für Node-Pakete |
| `moduleResolution: "classic"` | entfernt | auf `"bundler"` umstellen |
| `target: "es5"` | Fehler in 7.0 | mindestens `"es2015"`, besser aktuelles `"es2022"`+ |
| `downlevelIteration` | Fehler in 7.0 | entfernen |
| `esModuleInterop: false` | nicht mehr erlaubt | Option entfernen, ggf. `import * as` durch Default-Imports ersetzen |
| `alwaysStrict: false` | Fehler in 7.0 | entfernen, Code ist immer im Strict Mode |
| `outFile`, `module: "amd"/"umd"` | entfernt | Bundling dem Bundler überlassen |
| `import x from "./data.json" assert { type: "json" }` | Fehler | `with { type: "json" }` verwenden |

Eine moderne `tsconfig.app.json` für ein Vite-React-Projekt, die unter 6.0 und 7.0 ohne Warnungen läuft, kann so aussehen:

```json
{
  "compilerOptions": {
    "target": "es2022",
    "lib": ["es2023", "dom"],
    "module": "esnext",
    "moduleResolution": "bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noEmit": true,
    "isolatedModules": true,
    "verbatimModuleSyntax": true,
    "skipLibCheck": true,
    "types": ["vite/client"],
    "paths": {
      "@/*": ["./src/*"]
    }
  },
  "include": ["src"]
}
```

Eine kleine Vereinfachung gibt es nebenbei: `dom.iterable` und `dom.asynciterable` sind jetzt Teil von `dom`. `"lib": ["dom"]` reicht aus, um über `NodeList` oder `HTMLCollection` zu iterieren.

### Strengere Inferenz bei generischem JSX

Eine Änderung aus 6.0 betrifft React direkt: Funktionsausdrücke in generischen Aufrufen – und explizit auch in generischem JSX – werden strenger geprüft. Wenn du generische Komponenten wie Tabellen oder Select-Felder baust, kann es passieren, dass TypeScript den Typparameter nicht mehr aus einem Callback ableitet. Die Lösung ist meist ein expliziter Typparameter direkt am JSX-Element:

```tsx
type SelectProps<T> = {
  items: T[];
  getLabel: (item: T) => string;
  onSelect: (item: T) => void;
};

function Select<T>({ items, getLabel, onSelect }: SelectProps<T>) {
  return (
    <ul>
      {items.map((item) => (
        <li key={getLabel(item)} onClick={() => onSelect(item)}>
          {getLabel(item)}
        </li>
      ))}
    </ul>
  );
}

// Bei Inferenz-Problemen: Typparameter explizit angeben
<Select<User>
  items={users}
  getLabel={(user) => user.name}
  onSelect={(user) => setSelectedUser(user)}
/>;
```

### `stableTypeOrdering` als Generalprobe

TypeScript 7 sortiert Typen intern deterministisch, damit die parallele Prüfung reproduzierbare Ergebnisse liefert. Mit dem Flag `--stableTypeOrdering` kannst du dieses Verhalten schon unter 6.0 simulieren. Das Flag kann den Typecheck um bis zu 25 % verlangsamen und ist nicht für den Dauerbetrieb gedacht – als einmaliger Testlauf vor der Migration ist es aber ideal:

```bash
npx tsc --noEmit --stableTypeOrdering
```

Fehler, die nur mit diesem Flag auftauchen, lassen sich fast immer mit expliziten Typargumenten oder Typannotationen an Variablen beheben.

## Schritt 3: Auf TypeScript 7.0 umsteigen

Läuft dein Projekt unter 6.0 ohne Warnungen, ist der eigentliche Umstieg unspektakulär. TypeScript 7 wird ganz normal über das Paket `typescript` installiert und liefert weiterhin das Kommando `tsc`:

```bash
npm install -D typescript@^7
npx tsc --noEmit
```

### Parallelisierung einstellen

TypeScript 7 bringt zwei neue, noch experimentelle Flags mit:

- `--checkers <n>` legt die Anzahl der parallelen Type-Checker fest (Default: 4).
- `--builders <n>` baut Project References parallel und multipliziert sich mit `--checkers`.

Für CI-Runner mit vielen Kernen lohnt sich ein Experiment:

```json
// package.json
{
  "scripts": {
    "typecheck": "tsc --noEmit --checkers 8"
  }
}
```

Mehr Checker bedeuten mehr Speicherverbrauch. Wenn du auf kleinen Runnern Probleme bekommst oder ein Verhalten debuggen willst, schaltet `--singleThreaded` die Parallelisierung komplett ab.

### Tools, die die TypeScript-API brauchen

Der wichtigste Haken: TypeScript 7.0 hat noch keine programmatische API. Die soll erst mit 7.1 kommen. Tools, die TypeScript als Bibliothek laden, funktionieren deshalb vorerst nur mit 6.0. Microsoft nennt typescript-eslint als Beispiel – und das betrifft fast jedes React-Projekt mit typbasierten Lint-Regeln.

Die Lösung sind npm-Aliase. Microsoft stellt dafür das Paket `@typescript/typescript6` bereit, das die 6.0-API re-exportiert und ein `tsc6`-Kommando mitbringt:

```json
// package.json
{
  "devDependencies": {
    "typescript": "npm:@typescript/typescript6@^6.0.2",
    "@typescript/native": "npm:typescript@^7.0.2"
  }
}
```

Mit diesem Setup laden typescript-eslint und andere Tools weiterhin die 6.0-API über den Paketnamen `typescript`, während dein Typecheck-Skript den nativen 7.0-Compiler aus `@typescript/native` nutzt. Prüfe nach der Installation mit `ls node_modules/.bin`, unter welchen Namen die beiden Compiler verlinkt sind (6.0 bringt zusätzlich `tsc6` mit), und richte dein `typecheck`-Skript entsprechend ein.

### Next.js: CLI-Checker für `next build`

Next.js prüft beim `next build` standardmäßig die Typen. Weil TypeScript 7 keine JavaScript-API hat, ruft Next.js in aktuellen Versionen stattdessen das projektlokale `tsc` als CLI auf. Laut Next.js-Dokumentation ist dieser CLI-Checker inzwischen der Default – in älteren 16.x-Versionen musst du ihn eventuell noch über `experimental.useTypeScriptCli` aktivieren. Ein Blick in die Doku deiner Next.js-Version lohnt sich.

Zwei Dinge ändern sich dabei:

- Fehlermeldungen kommen direkt aus `tsc`, ohne die Next.js-spezifischen Code-Frames.
- Geprüft wird das komplette Projekt laut `tsconfig`, inklusive Testdateien.

Setzt du `experimental.useTypeScriptCli: false`, während TypeScript 7 installiert ist, bricht `next build` mit einer Fehlermeldung ab.

### Editor-Support

In VS Code liefert die Extension `TypeScriptTeam.native-preview` den neuen, LSP-basierten Language Server. Über die Befehle „Enable/Disable TypeScript 7 Language Server" kannst du zwischen den Versionen wechseln. Microsoft berichtet von über 80 % weniger Language-Server-Fehlern und über 60 % weniger Abstürzen im Vergleich zu 6.0. JSX-spezifische Features wie Linked Editing von Tags und Tag-Completion sind ebenfalls an Bord.

## Breaking Changes, die du kennen solltest

Neben den entfernten Optionen gibt es zwei inhaltliche Änderungen, die in React-Projekten selten, aber gelegentlich auftauchen:

1. **Template-Literal-Inferenz mit Unicode**: TypeScript 7 behandelt Unicode-Codepoints wie `"😀"` als eine Einheit statt als zwei UTF-16-Code-Units. Wenn du Typen hast, die Strings zeichenweise zerlegen, kann sich das Ergebnis ändern.
2. **JavaScript-Support überarbeitet**: Wenn dein React-Projekt noch `.jsx`-Dateien mit JSDoc-Typen und `checkJs` nutzt, prüfe die `CHANGES.md` im Repository `microsoft/typescript-go`. Unter anderem kann ein Wert nicht mehr direkt als Typ verwendet werden (nutze `typeof`), und `@class` macht eine Funktion nicht mehr zum Konstruktor.

## Migrations-Checkliste für React-Projekte

1. **Auf 6.0 aktualisieren** und `npx tsc --noEmit` laufen lassen
2. **`types` explizit setzen**, z. B. `["vite/client"]`, `["node"]`, `["vitest/globals"]`
3. **`baseUrl` entfernen** und `paths` mit `./` prefixen
4. **`moduleResolution` auf `"bundler"`** umstellen, falls noch `"node"` gesetzt ist
5. **Abgekündigte Optionen entfernen** (`target: es5`, `downlevelIteration`, `esModuleInterop: false` …)
6. **Generalprobe mit `--stableTypeOrdering`** durchführen
7. **TypeScript 7 installieren** – bei typescript-eslint & Co. per npm-Alias parallel zu 6.0
8. **`--checkers` in der CI ausprobieren** und die Build-Zeiten vergleichen

## Fazit

TypeScript 7 ist eines der seltenen Upgrades, bei denen du ohne neue Patterns oder Umdenken sofort einen messbaren Gewinn bekommst. Die eigentliche Arbeit steckt im Schritt auf 6.0: `types`, `baseUrl` und `moduleResolution` aufräumen. Das ist in den meisten React-Projekten in einer Stunde erledigt und macht die `tsconfig` ganz nebenbei übersichtlicher. Danach wartet ein Typecheck, der statt Minuten oft nur noch Sekunden dauert.

Einziger Wermutstropfen bleibt die fehlende API bis TypeScript 7.1. Mit dem npm-Alias-Setup lässt sich das aber gut überbrücken – und die Vorteile in Editor und CI kannst du schon heute mitnehmen.

[[cta:training-bottom]]

## Quellen & Weiterführende Links

- 📰 [Announcing TypeScript 6.0 – Microsoft DevBlogs](https://devblogs.microsoft.com/typescript/announcing-typescript-6-0/)
- 📰 [Announcing TypeScript 7.0 – Microsoft DevBlogs](https://devblogs.microsoft.com/typescript/announcing-typescript-7-0/)
- 📚 [Next.js: `useTypeScriptCli`](https://nextjs.org/docs/app/api-reference/config/next-config-js/useTypeScriptCli)
- 💻 [microsoft/typescript-go auf GitHub](https://github.com/microsoft/typescript-go)
- 🎓 **Workshops & Kurse**:
  - [React & TypeScript – Komponenten, Reaktivität & Schnittstellen](https://workshops.de/seminare-schulungen-kurse/react-typescript) — React mit TypeScript von Grund auf, inklusive Testing mit Vitest
  - [TypeScript Intensiv-Schulung](https://workshops.de/seminare-schulungen-kurse/typescript) — Typen, Generics und Module im Detail

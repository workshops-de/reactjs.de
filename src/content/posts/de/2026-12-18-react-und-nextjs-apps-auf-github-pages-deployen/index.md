---
title: "React- und Next.js-Apps kostenlos auf GitHub Pages deployen"
description: "Schritt-für-Schritt-Anleitung: Vite-React-Apps und Next.js mit Static Export per GitHub Actions auf GitHub Pages veröffentlichen – inklusive base-Pfad, Client-Side-Routing und eigener Domain mit HTTPS."
author: "Robin Böhm"
published_at: 2026-12-18T11:00:00.000Z
categories: "react nextjs vite deployment tutorial"
header_image: "./header.jpg"
---

**TL;DR:** GitHub Pages ist ein kostenloser Hosting-Dienst für statische Seiten – und damit perfekt für React-SPAs, Portfolios, Dokumentationen oder Prototypen. Mit einem GitHub-Actions-Workflow baust und veröffentlichst du deine Vite-App oder dein Next.js-Projekt bei jedem Push automatisch. Die drei typischen Stolperfallen sind der Unterpfad `/repo-name/`, Client-Side-Routing ohne Server und das Next.js-Image-Optimizing. Hier zeigen wir, wie du alle drei löst.

Für viele React-Projekte braucht es keinen Server: eine Demo für den nächsten Konferenz-Talk, ein Portfolio, die Dokumentation einer Komponentenbibliothek oder ein interner Prototyp. GitHub Pages hostet solche Seiten direkt aus deinem Repository – ohne Kreditkarte, mit HTTPS und optional unter deiner eigenen Domain. Das GitHub-Team hat im Frühjahr 2026 in der Reihe „GitHub for Beginners" einen Einsteiger-Guide zu GitHub Pages veröffentlicht, der als Beispiel ausgerechnet eine Next.js-Seite nutzt. Wir gehen einen Schritt weiter und zeigen die Details, auf die es bei React-Apps ankommt.

[[cta:training-top]]

## Die wichtigsten Punkte

- 💸 **Kostenlos**: GitHub Pages hostet statische Seiten ohne Zusatzkosten
- 🌐 **URL-Schema**: `https://USERNAME.github.io/REPOSITORY-NAME/` oder eine eigene Domain
- 🔁 **Automatisches Deployment**: Per GitHub Actions bei jedem Push auf `main`
- ⚛️ **Funktioniert mit**: Vite + React (SPA) und Next.js mit `output: "export"`
- ⚠️ **Wichtig**: Auch bei privaten Repositories ist die veröffentlichte Seite öffentlich

## Was GitHub Pages kann – und was nicht

GitHub Pages liefert ausschließlich statische Dateien aus: HTML, CSS, JavaScript, Bilder. Es gibt keine Node.js-Laufzeit auf dem Server. Für React bedeutet das:

| Funktioniert | Funktioniert nicht |
|---|---|
| Client-seitige React-Apps (Vite, CRA-Nachfolger) | React Server Components zur Laufzeit |
| Next.js mit Static Export (`output: "export"`) | Next.js Server Actions, Route Handlers mit Request-Daten |
| Statisch generierte Seiten (SSG) | Middleware, ISR, On-Demand-Revalidation |
| Client-seitiges Datenladen von externen APIs | Next.js Image Optimization zur Laufzeit |

Brauchst du Server-Features, ist eine Plattform wie Vercel, Netlify, Firebase Hosting mit Functions oder ein eigener Node-Server die richtige Wahl. Für alles andere ist GitHub Pages eine schlanke, kostenlose Option.

## Variante 1: Vite + React auf GitHub Pages

### Den base-Pfad setzen

Der häufigste Fehler beim ersten Deployment: Die Seite bleibt weiß, und in der Konsole erscheinen 404-Fehler für `/assets/index-abc123.js`. Der Grund: Deine App liegt nicht unter `/`, sondern unter `/REPOSITORY-NAME/`. Vite muss das beim Build wissen.

```ts
// vite.config.ts
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";

export default defineConfig({
  plugins: [react()],
  // Name deines Repositories – mit Slash am Anfang und Ende
  base: "/mein-react-projekt/",
});
```

Nutzt du eine eigene Domain oder ein Repository namens `USERNAME.github.io`, liegt die Seite direkt unter `/` und du kannst `base` weglassen.

### React Router mit base-Pfad

Wenn du React Router verwendest, muss auch der Router den Unterpfad kennen. Vite stellt den konfigurierten Wert als `import.meta.env.BASE_URL` bereit:

```tsx
// main.tsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import { BrowserRouter } from "react-router";
import App from "./App";

createRoot(document.getElementById("root")!).render(
  <StrictMode>
    <BrowserRouter basename={import.meta.env.BASE_URL}>
      <App />
    </BrowserRouter>
  </StrictMode>
);
```

### Client-Side-Routing: Das 404-Problem

GitHub Pages kennt deine Routen nicht. Rufst du `https://username.github.io/mein-react-projekt/kurse/react` direkt auf oder lädst die Seite neu, sucht der Server nach einer Datei `kurse/react/index.html` – und findet sie nicht.

Der pragmatische Workaround: GitHub Pages liefert bei unbekannten Pfaden die Datei `404.html` aus. Kopierst du deine `index.html` beim Build nach `404.html`, startet die React-App trotzdem und der Router übernimmt:

```json
// package.json
{
  "scripts": {
    "build": "tsc -b && vite build",
    "postbuild": "cp dist/index.html dist/404.html"
  }
}
```

Der Haken: Der Server antwortet dabei technisch mit dem Statuscode 404. Für Nutzer ist das unsichtbar, für Suchmaschinen aber nicht ideal. Ist SEO wichtig, sind zwei Alternativen sinnvoll:

- **`HashRouter`** statt `BrowserRouter` – URLs sehen dann aus wie `/#/kurse/react`, funktionieren aber ohne Tricks.
- **Prerendering** bzw. ein Framework mit Static Site Generation (z. B. Next.js Static Export oder Astro), das für jede Route eine eigene HTML-Datei erzeugt.

### Der GitHub-Actions-Workflow

Lege die Datei `.github/workflows/deploy.yml` an:

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: read
  pages: write
  id-token: write

concurrency:
  group: "pages"
  cancel-in-progress: false

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "24"
          cache: npm
      - run: npm ci
      - run: npm run build
      - uses: actions/configure-pages@v5
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./dist

  deploy:
    needs: build
    runs-on: ubuntu-latest
    environment:
      name: github-pages
      url: ${{ steps.deployment.outputs.page_url }}
    steps:
      - name: Deploy to GitHub Pages
        id: deployment
        uses: actions/deploy-pages@v5
```

Ein paar Details dazu:

- **`permissions`**: `pages: write` und `id-token: write` sind nötig, damit der Workflow auf GitHub Pages deployen darf.
- **`concurrency`**: Verhindert, dass sich zwei Deployments überholen. Laufende Deployments werden nicht abgebrochen.
- **`workflow_dispatch`**: Erlaubt dir, das Deployment manuell im Actions-Tab zu starten.

### GitHub Pages aktivieren

Bevor der Workflow deployen kann, musst du GitHub Pages im Repository einschalten:

1. Öffne **Settings → Pages**.
2. Wähle unter **Build and deployment → Source** den Eintrag **GitHub Actions**.
3. Pushe den Workflow auf `main` und beobachte den Lauf im **Actions**-Tab.

Nach dem erfolgreichen Durchlauf siehst du im Job `deploy` den Link zu deiner Seite.

## Variante 2: Next.js mit Static Export

Next.js kann deine App komplett als statische Dateien exportieren. Jede Route wird dabei zu einer eigenen HTML-Datei – das Routing-Problem aus Variante 1 entfällt also.

### next.config.ts anpassen

```ts
// next.config.ts
import type { NextConfig } from "next";

const repoName = "mein-next-projekt";
const isProd = process.env.NODE_ENV === "production";

const nextConfig: NextConfig = {
  output: "export",
  basePath: isProd ? `/${repoName}` : "",
  images: {
    unoptimized: true,
  },
  trailingSlash: true,
};

export default nextConfig;
```

Was die Optionen bewirken:

- **`output: "export"`** erzeugt beim `next build` einen Ordner `out/` mit statischen Dateien.
- **`basePath`** entspricht Vites `base` – nötig, solange du keine eigene Domain nutzt.
- **`images.unoptimized`** ist Pflicht, weil die Next.js-Bildoptimierung einen Server benötigt.
- **`trailingSlash: true`** erzeugt `kurse/index.html` statt `kurse.html`. Damit funktionieren URLs mit und ohne Slash zuverlässig auf GitHub Pages.

Achte darauf, dass deine App keine Server-only-Features nutzt. Server Components sind erlaubt, solange sie beim Build gerendert werden können. Dynamische Routen wie `app/kurse/[slug]/page.tsx` brauchen `generateStaticParams`, damit Next.js weiß, welche Seiten erzeugt werden sollen:

```tsx
// app/kurse/[slug]/page.tsx
import { getAllCourses, getCourse } from "@/lib/courses";

export async function generateStaticParams() {
  const courses = await getAllCourses();
  return courses.map((course) => ({ slug: course.slug }));
}

export default async function CoursePage({
  params,
}: {
  params: Promise<{ slug: string }>;
}) {
  const { slug } = await params;
  const course = await getCourse(slug);
  return <h1>{course.title}</h1>;
}
```

### Der Workflow für Next.js

GitHub stellt unter **Settings → Pages → GitHub Actions** einen fertigen Next.js-Workflow zur Auswahl. Er erkennt npm oder Yarn am Lockfile, cached den `.next/cache`-Ordner und lädt den `out/`-Ordner als Artefakt hoch. In reduzierter Form sieht der Build-Job so aus:

```yaml
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "24"
          cache: npm
      - uses: actions/cache@v4
        with:
          path: .next/cache
          key: ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-${{ hashFiles('**/*.[jt]s', '**/*.[jt]sx') }}
          restore-keys: |
            ${{ runner.os }}-nextjs-${{ hashFiles('**/package-lock.json') }}-
      - run: npm ci
      - run: npx next build
      - uses: actions/upload-pages-artifact@v3
        with:
          path: ./out
```

Der `deploy`-Job ist identisch zur Vite-Variante. Im Original-Workflow von GitHub findest du zusätzlich den Schritt `actions/configure-pages@v5` mit `static_site_generator: next`. Er versucht, `basePath` und `images.unoptimized` automatisch in deine Next.js-Konfiguration einzutragen. Da wir beides oben explizit setzen, ist die Konfiguration nachvollziehbarer und funktioniert auch lokal mit `next build` identisch.

### Die .nojekyll-Datei

GitHub Pages verarbeitet Inhalte standardmäßig mit Jekyll – und Jekyll ignoriert Ordner, die mit einem Unterstrich beginnen. Next.js legt seine Assets aber unter `_next/` ab. Beim Deployment über GitHub Actions mit `upload-pages-artifact` und `deploy-pages` läuft Jekyll nicht, das Problem tritt also nicht auf. Deployst du dagegen per „Deploy from a branch" (etwa mit dem `gh-pages`-Paket), lege eine leere Datei `public/.nojekyll` an, damit sie im `out/`-Ordner landet.

## Eigene Domain mit HTTPS

Statt `username.github.io/repo` kannst du eine eigene Domain wie `demo.meine-firma.de` verwenden:

1. **DNS konfigurieren**: Lege beim Domain-Anbieter einen `CNAME`-Eintrag an, der auf `USERNAME.github.io` zeigt (für Subdomains). Für Apex-Domains ohne Subdomain nutzt du die von GitHub dokumentierten `A`- bzw. `AAAA`-Einträge.
2. **Domain verifizieren**: In den Einstellungen deines Profils oder deiner Organisation unter **Pages** kannst du die Domain verifizieren. Das schützt davor, dass jemand anderes sie für ein eigenes Repository übernimmt.
3. **Domain eintragen**: Unter **Settings → Pages → Custom domain** die Domain eintragen und speichern. GitHub prüft die DNS-Konfiguration automatisch – ein grüner Haken zeigt den Erfolg.
4. **HTTPS erzwingen**: Aktiviere **Enforce HTTPS**. GitHub stellt automatisch ein kostenloses Zertifikat aus.

Wichtig: Mit eigener Domain liegt deine App unter `/`. Entferne dann `base` in der Vite-Konfiguration bzw. `basePath` in der Next.js-Konfiguration – sonst lädt die Seite ihre Assets vom falschen Pfad.

## Häufige Fehler und schnelle Lösungen

| Symptom | Ursache | Lösung |
|---|---|---|
| Weiße Seite, 404 auf `/assets/*.js` | `base` fehlt | `base: "/repo-name/"` in `vite.config.ts` |
| Reload auf Unterseite gibt 404 | Client-Side-Routing | `404.html`-Fallback oder `HashRouter` |
| Next.js-Bilder fehlen | Image Optimization braucht Server | `images: { unoptimized: true }` |
| `_next/`-Assets fehlen | Jekyll ignoriert `_`-Ordner | Deployment per Actions oder `.nojekyll` |
| Links zeigen auf `/kurse` statt `/repo/kurse` | Router ohne Basename | `basename={import.meta.env.BASE_URL}` bzw. `next/link` nutzen |
| Workflow schlägt mit Berechtigungsfehler fehl | Pages-Source nicht auf Actions | Settings → Pages → Source: GitHub Actions |

## Fazit

GitHub Pages ist für statische React-Apps eine der einfachsten Hosting-Optionen überhaupt: kein Account bei einem weiteren Anbieter, kein Kostenrisiko, Deployment bei jedem Push. Die meisten Probleme entstehen durch den Unterpfad `/repo-name/` – ist der in Vite oder Next.js korrekt gesetzt, läuft der Rest fast von selbst. Für SPAs mit `BrowserRouter` brauchst du zusätzlich den `404.html`-Trick, mit Next.js Static Export entfällt er komplett.

Denk nur daran: Alles, was auf GitHub Pages landet, ist öffentlich – auch aus privaten Repositories. Für interne Tools mit sensiblen Daten ist ein Hosting mit Zugriffsschutz die bessere Wahl.

[[cta:training-bottom]]

## Quellen & Weiterführende Links

- 📰 [GitHub for Beginners: Getting started with GitHub Pages](https://github.blog/developer-skills/github/github-for-beginners-getting-started-with-github-pages/)
- 📚 [GitHub Docs: Using custom workflows with GitHub Pages](https://docs.github.com/en/pages/getting-started-with-github-pages/using-custom-workflows-with-github-pages)
- 📚 [Vite: Deploying a Static Site](https://vite.dev/guide/static-deploy)
- 📚 [Next.js: Static Exports](https://nextjs.org/docs/app/guides/static-exports)
- 💻 [GitHub Starter Workflows für Pages](https://github.com/actions/starter-workflows/tree/main/pages)
- 🎓 **Workshops & Kurse**:
  - [React & TypeScript – Komponenten, Reaktivität & Schnittstellen](https://workshops.de/seminare-schulungen-kurse/react-typescript) — React-Grundlagen inklusive Routing und Build-Setup
  - [React: Modul 2 – Architektur & Qualität](https://workshops.de/seminare-schulungen-kurse/react-advanced) — Fortgeschrittene Patterns für größere React-Anwendungen

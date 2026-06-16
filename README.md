# Claude & Anthropic — Release-Timeline (Jan–Jun 2026)

Eine interaktive, quellengeprüfte Chronologie **aller** Feature-, Modell- und Plattform-Releases
von Anthropic / Claude im ersten Halbjahr 2026 — über App, Claude Code, Cowork, Plattform/API,
Integrationen, Modelle und Enterprise hinweg. **71 Einträge**, jeder mit Link zur offiziellen Mitteilung.

➡️ **[Live ansehen](https://gu.kuble.com/anthropic-claude-timeline/)** · oder lokal: `index.html` im Browser öffnen.

Die Seite besteht aus statischen Dateien und ist ohne Build deploybar, z. B. unter `/anthropic-claude-timeline/`.

## Features

- 🔍 **Live-Suche** mit Treffer-Highlighting (`/` fokussiert das Feld, `Esc` leert)
- 🎯 **Bereichs-Filter** (klickbare Chips + Karten-Tags) mit Live-Trefferzählern
- ★ **Nur-Highlights**-Modus für die Modell-Launches
- 🧭 **Monats-Navigation** mit Scroll-Spy
- 📈 Fortschrittsbalken, Scroll-Reveal-Animationen, Back-to-Top
- 📊 Live-Zähler „zeigt X von 71"
- Vollständig **datengetrieben** (ein `DATA`-Array im `<script>`) — Einträge ergänzen ist ein Einzeiler

## Quellen & Methode

Jeder Eintrag wurde gegen die offiziellen Anthropic-Quellen verifiziert:

- [Claude Apps Release Notes](https://support.claude.com/en/articles/12138966-release-notes)
- [Claude Platform / API Release Notes](https://platform.claude.com/docs/en/release-notes/overview)
- [Claude Code „What's new"](https://code.claude.com/docs/en/whats-new)
- [Anthropic News](https://www.anthropic.com/news)

**Korrekturen gegenüber der Erstrecherche:** Routines & xhigh-Bundle 14.→13. April ·
„Desktop-App Redesign" (April) gestrichen (unbelegt) · „ultracode" → `/effort xhigh` ·
Analytics-API ohne „Claude Code Remote" · Remote Control ohne offizielles Datum.

**Hinweise:** Claude-Code-Daten stammen aus Wochen-Digests („Week N") — angegeben ist jeweils
der erste Tag der Woche. Plattform-Permalinks nutzen Datums-Anker. Der reine CLI-Changelog
(340+ Einträge ohne Datum) ist auf echte Features reduziert.

Als Q1-Cross-Reference diente außerdem der Report
*„Everything Anthropic Shipped in Q1 2026"* von Aakash Gupta (Product Growth) —
Datums-Konflikte wurden zugunsten der offiziellen Release Notes aufgelöst.

## Lizenz

Code: MIT (siehe `LICENSE`). Die zugrunde liegenden Fakten/Daten stammen aus den
oben verlinkten offiziellen Anthropic-Veröffentlichungen.

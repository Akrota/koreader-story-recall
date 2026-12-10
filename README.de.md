<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Story Recall für KOReader

**Nach einer Pause wieder in die Geschichte finden.**<br>
Ein spoilerfreier KI-Rückblick, genau bis zu deiner Stelle im Buch.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-story-recall?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-story-recall/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-MIT-8b949e)

<a href="https://github.com/Akrota/koreader-story-recall/releases/latest/download/storyrecall.koplugin.zip"><img src="docs/download-de.svg" height="46" alt="ZIP herunterladen"></a>

[**Installieren**](#installieren) · [**Problem melden**](../../issues) · [**English**](README.md)

</div>

---

> **Stand: Beta (0.9.9).** Alle automatischen Tests bestehen unter Linux. Auf dem Kobo mit echten Gemini- und Claude-Anfragen getestet. Die anderen KI-Anbieter sind mit echten Anfragen noch nicht ausprobiert.

## Was es macht

- **Rückblick nach einer Pause.** Öffnest du ein Buch nach ein paar Tagen wieder, siehst du, was bisher geschah.
- **Wer war das noch mal?** Namen markieren und nachsehen. Das Lexikon listet Figuren, Orte und Gegenstände.
- **Reihen-Rückblick.** Neuer Band? Hol dir die vorherigen ins Gedächtnis.
- **Keine Spoiler.** Es erscheint nie mehr, als du gelesen hast.
- **Läuft offline,** sobald die Notizen fertig sind. Die KI wählst du selbst, zum Beispiel Google Gemini mit kostenlosem Kontingent.
- **Deutsch und Englisch:** das Plugin richtet sich nach der Sprache von KOReader.

<div align="center">

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/recap.png" width="260" alt="Rückblick: die Geschichte bisher, bis zu deiner Stelle"><br><sub>Rückblick: die Geschichte bisher, bis zu deiner Stelle</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/lexicon.png" width="260" alt="Story-Lexikon: Kategorien"><br><sub>Story-Lexikon: Kategorien</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/lexicon-entry.png" width="260" alt="Ein Lexikon-Eintrag mit Zustand, Beziehung und Verlauf"><br><sub>Ein Lexikon-Eintrag mit Zustand, Beziehung und Verlauf</sub></td></tr>
</table>

<sub>Die Bilder zeigen die englische Oberfläche. In einem deutschen KOReader sind die Texte deutsch.</sub>

</div>

<details>
<summary><b>Alle Funktionen im Detail</b></summary>

- **Rückblick nach einer Pause:** Öffnest du ein Buch nach einigen Tagen wieder, siehst du, was bisher geschah und wo die Geschichte gerade steht.
- **Story-Chronik:** Alle gelesenen Kapitel mit kurzer Zusammenfassung und deinen eigenen Notizen, dazu ein Sprung zu jedem Kapitel.
- **Reihen-Rückblick:** Beim Start eines neuen Bandes erfährst du, was in den vorherigen Bänden passiert ist.
  - Die Zusammenfassung jedes Bandes wird zusätzlich in einem Reihen-Archiv gesichert. Gelöschte Bücher bleiben also im Rückblick.
  - Hast du einen Band woanders gelesen, zum Beispiel auf Papier, kannst du ihn als „Schon woanders gelesen“ markieren.
  - Hast du die früheren Bände gar nicht digital, kann die KI sie aus dem Internet zusammenfassen. Das ist deutlich gekennzeichnet und zeigt die Quellen.
  - Übersetzungen mit anderem Reihennamen werden einmal nachgefragt und danach verknüpft.
  - Die Zusammenfassung eines fertig gelesenen Bandes entsteht in einer eigenen Anfrage (Handlung, Figuren, Stand am Ende). Im ☰ des Reihen-Rückblicks lässt sie sich neu schreiben.
- **Wer war das noch mal?** Einen Namen markieren und „Story-Kontext“ antippen. Du siehst, wer das ist, die Beziehung zur Hauptfigur und alles Bisherige, auf Wunsch auch die Textstellen. Das **Story-Lexikon** listet alle Figuren, Orte, Gegenstände und Gruppen nach Kategorien. Suche über alle Kategorien (findet sie nichts, kann die KI in den gelesenen Kapiteln nachsehen), Sortierung A–Z, nach Häufigkeit oder nach letztem Auftreten.
- **Geschichte bisher neu schreiben:** ein frischer Überblick aus allen Kapitel-Zusammenfassungen, eine Anfrage.
- **Eigene Notizen** zu jedem Kapitel.
- **KI-Notizen korrigieren:** Du kannst Zusammenfassungen von Hand verbessern, das Original bleibt erhalten.
- **Frühere KI-Notizen:** Erstellst du die KI-Notizen neu (z. B. mit einem anderen Anbieter), bleibt der alte Stand aufgehoben, bis zu zwei pro Anbieter. Du kannst ohne neue Anfragen zurückwechseln.
- **Export** als Markdown-Datei neben dem Buch.
- **ZenOS-Einbindung:** Home-Widget, Aktionen für Controls, Navbar und Launcher, Knopf im Markieren-Menü. Das Plugin funktioniert auch ohne ZenOS.
- **Sprache der Notizen:** Standardmäßig in der Sprache von KOReader, auch bei englischen Büchern. Alternativ in der Sprache des Buches.

Nichts zeigt mehr als das, was du gelesen hast. Wer im Inhaltsverzeichnis vorspringt, schaltet dadurch nichts frei.

</details>

<details>
<summary><b>KI und Datenschutz</b></summary>

Die Kapitel-Notizen erstellt eine KI deiner Wahl:
- Google Gemini (mit kostenlosem Kontingent)
- Claude
- OpenAI
- OpenRouter
- Mistral
- DeepSeek
- ein eigener OpenAI-kompatibler Dienst

**Getestet sind bisher nur Google Gemini und Claude** mit echten Anfragen. Die anderen Anbieter sind nach ihrer Dokumentation eingebaut, aber noch nicht mit echten Anfragen getestet. Rückmeldungen dazu sind willkommen.

Jedes Kapitel wird **einmal** verschickt. Danach funktioniert alles offline auf dem E-Reader, ein Heimcomputer ist nicht nötig. Der API-Schlüssel bleibt auf dem Gerät und geht nur an den gewählten Anbieter. Beim kostenlosen Gemini-Zugang darf Google die Texte zum Training verwenden.

Wissen über Figuren wird nur ergänzt, nie gekürzt oder überschrieben.

Ist der Anbieter überlastet, wartet das Plugin standardmäßig und versucht es später mit demselben Modell weiter. Auf Wunsch wechselt es nach drei Fehlversuchen zu einem anderen Modell. Was ein Buch ungefähr kostet und wie man spart, steht in der Anleitung (Einstellungen → Wie funktioniert das?).

</details>

<details>
<summary><b>Weitere Bildschirmfotos</b></summary>

<table>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/menu.png" width="260" alt="Hauptmenü"><br><sub>Hauptmenü</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/break-prompt.png" width="260" alt="Angebot eines Rückblicks nach einer Pause"><br><sub>Angebot eines Rückblicks nach einer Pause</sub></td><td align="center" valign="top" width="33%"><img src="docs/screenshots/book-menu.png" width="260" alt="Untermenü Buch und Notizen"><br><sub>Untermenü Buch und Notizen</sub></td></tr>
<tr><td align="center" valign="top" width="33%"><img src="docs/screenshots/settings.png" width="260" alt="KI-Einstellungen"><br><sub>KI-Einstellungen</sub></td></tr>
</table>

</details>

## Installieren

1. [**ZIP herunterladen**](https://github.com/Akrota/koreader-story-recall/releases/latest/download/storyrecall.koplugin.zip) und entpacken. Ältere Versionen stehen unter [Releases](../../releases).
2. Den Ordner **`storyrecall.koplugin`** in KOReaders `plugins`-Ordner kopieren. Auf dem Kobo ist das `.adds/koreader/plugins/`.
3. KOReader neu starten und ein Buch öffnen. Eine kurze Anleitung erscheint.
4. **Werkzeuge → Story Recall → Einstellungen → KI → API-Schlüssel einrichten:** Den QR-Code mit dem Handy scannen und den Schlüssel einfügen.
5. „Jetzt starten“ antippen. Standardmäßig arbeitet das Plugin danach von selbst weiter, wenn das Gerät am Ladekabel hängt.

Mehr zur Bedienung steht in [`storyrecall.koplugin/README.md`](storyrecall.koplugin/README.md).

<details>
<summary><b>Tests</b></summary>

In `tests/` liegen KOReader-Test-Patches (`2-storyrecall-*.lua`), Einzeltests ohne KOReader (`unit_*.lua`) und Skripte zum Erzeugen der Testbücher. In `testbooks/` liegen zwei erzeugte, rechtefreie Bücher. Für jeden Test **einen** Patch nach `patches/` im KOReader-Ordner kopieren. Den ganzen Ablauf zeigt `tests/run_tests_mac.sh`.

</details>

## Weitere KOReader-Plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh gegen Ghosting, dunkle Ränder und Uhr für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tonwertkurve für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-für-Panel-Ansicht (Fork von JorgeTheFox)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-dual-page/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-dual-page"><b>Comic Dual Page</b></a><br>Doppelseiten mit Erkennung (Fork von KORComic)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Comics, PDF und EPUB auf dem Gerät in CBZ umwandeln</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic-Ordner zu Reihen mit Bandnummern</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive als Cloud-Bibliothek</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Gitarren-Tabs und Chords für E-Ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>WLAN anlassen, solange das Gerät lädt</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Geste für den ZenOS-Seitenbrowser</td></tr>
</table>

## Wer das gemacht hat

Der Code wurde vollständig von **Claude** geschrieben, einer KI von Anthropic. Geschrieben wurde er in Claude Code auf einem Mac, mit Code-Review und Tests durch ein zweites Claude unter Windows/Linux. Der Inhaber dieses Projekts hatte die Idee, hat das Plugin getestet und Rückmeldungen gegeben, aber keinen Code geschrieben.

Es gibt keine Garantie und keinen festen Support. Fehlermeldungen sind als [Issue](../../issues) willkommen. Bitte die `crash.log` aus dem KOReader-Ordner anhängen und vorher prüfen, dass kein API-Schlüssel darin steht.

## Danksagung

Die Anbindung der KI-Anbieter ist vom KOReader-Plugin [X-Ray](https://github.com/ultimatejimmy/xray.koplugin) inspiriert.

## Lizenz

[MIT](LICENSE)

# Language

> **In one minute.** The interface speaks English, Italian, French, German, Spanish, Portuguese, Japanese and Chinese. You pick the language at the bottom of the left menu, and the app changes at once. Your shows, the reports and this wiki stay as they are.

*New in 2.7, five more languages in 3.0.2.* The interface speaks English, Italiano, Français, Deutsch, Español, Português, 日本語 (Japanese) and 中文 (Simplified Chinese).

## Change it

Use the language box at the bottom of the left menu, under *Files*. Or press **⌘K / Ctrl+K** and type *Language*. The browser remembers the choice, and English is the default.

## What is translated

The interface: menus, buttons, headings, tooltips, hints, messages and dialogs. Numbers and names inside a sentence stay where they are (*12 funzioni*, *Fixture « Wing Left »*).

## What is not

- **Your show's data.** Function, fixture, group and VC widget names stay as you wrote them.
- **Files the tools write**: reports, PDFs, CSVs, setlist and tablet pages, and the Dictionary.
- **This wiki**, which is English only.
- The pages of this wiki keep their English names, so the interface may call a tool *Avvio rapido* or *クイックスタート* while its wiki page is *Quick Start*. The tool names are translated since 3.0.3.
- Italian and French keep *chaser*, *scene* and *mesh* in English. German, Spanish, Portuguese, Japanese and Chinese use the stage word their crews use where there is one (*Szene*, *escena*, *シーン*, *场景*) and keep *chaser* where it is the usual word.

## Fix a translation or add a language

The words are in `static/i18n/` in the program folder, one file per language: `it.json`, `fr.json`, `de.json`, `es.json`, `pt.json`, `ja.json` and `zh.json`. Each line holds the English text and its translation, and `{0}`, `{1}` stand for a part that changes (*"{0} functions"*). Edit a line and reload the page. Anything missing stays English, so a new language can start small: copy `it.json` to, say, `nl.json`, translate it, and add the language to the list at the top of `static/js/i18n.js`.

`python tools/i18n_extract.py --missing it` lists what a language still lacks.

The translations were written with an AI assistant and checked on the screens, not by native speakers. Portuguese follows the European spelling (*ficheiro*, *ecrã*) and Chinese is Simplified. If a line reads badly, please say so on the forum or in an issue, or send the corrected line.

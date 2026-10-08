# 🌐 Language

*New in 2.7.* The interface speaks **English**, **Italiano** and **Français**.

## Change it

Use the language box at the bottom of the left menu, under *Files*. Or press **⌘K / Ctrl+K** and type *Language*. The browser remembers the choice, and English is the default.

## What is translated

The interface: menus, buttons, headings, tooltips, hints, messages and dialogs. Numbers and names inside a sentence stay where they are (*12 funzioni*, *Fixture « Wing Left »*).

## What is not

- **Your show's data.** Function, fixture, group and VC widget names stay as you wrote them.
- **Files the tools write**: reports, PDFs, CSVs, setlist and tablet pages, and the Dictionary.
- **This wiki**, which is English only.
- Technical words that musicians use in English (*chaser*, *scene*, *mesh*, *Doctor*, the tool names) stay English in all three languages.

## Fix a translation or add a language

The words are in `static/i18n/it.json` and `fr.json` in the program folder. Each line holds the English text and its translation, and `{0}`, `{1}` stand for a part that changes (*"{0} functions"*). Edit a line and reload the page. Anything missing stays English, so a new language can start small: copy `it.json` to, say, `es.json`, translate it, and add the language to the list at the top of `static/js/i18n.js`.

`python tools/i18n_extract.py --missing it` lists what a language still lacks.

The translations were first written with an AI assistant and checked on the screens. If one reads badly, please say so on the forum or in an issue.

# Slac Launcher — Translations

This repository contains the interface translations for **Slac Launcher**.
The launcher downloads them on startup (branch `main`) and applies them right away —
no launcher update is needed to fix a translation or to add a new language.

## About Slac Launcher

Slac Launcher is a desktop Minecraft: Java Edition launcher for Windows, written in C++ and Qt 6.

- **Instances** — separate game folders with their own Minecraft version, mod loader
  (vanilla, Fabric or Quilt), memory, JVM arguments and Java. The version and the loader
  can be changed at any time.
- **Mods, resource packs and shaders** from **Modrinth** and **CurseForge**: search with
  descriptions and images, install several at once, required dependencies are downloaded
  automatically, pick a specific version, update, enable/disable and remove installed ones.
- **Java** — the right Java runtime for each Minecraft version is downloaded automatically
  (or chosen manually).
- **Accounts** — Microsoft, Ely.by and offline.
- **Console** — game output inside the launcher, with the log of the last run.
- **Updates** — the launcher checks GitHub Releases and installs new versions itself.
- **Languages** — English, Russian and Ukrainian are built in; more can be added here.

## Files

| File | Purpose |
|---|---|
| `languages.json` | List of languages shown in the launcher settings. `code` is the file name, `name` is the language name written in that language. |
| `en.json`, `ru.json`, `uk.json`, … | Translations. **Key** — the English source text, **value** — the translation. |
| `template.json` | Every launcher string with an empty translation — a starting point for a new language. |

Some keys have a context in parentheses, e.g. `mods (genitive)` or `Cancel (action)`.
The same English word is used in several places where other languages need different
forms — translate the key according to its context and do not copy the parentheses.

## Fixing a translation

Edit the value in the right `<code>.json` file and commit. Do **not** change the keys —
the launcher finds strings by them. An empty value means the built-in translation
(or the English text) is used.

Keep placeholders such as `%1`, `%2` and line breaks `\n` — the launcher puts values there.

## Adding a language

1. Copy `template.json` to `<code>.json` (for example `de.json`) and fill in the translations.
2. Add the language to `languages.json`: `{"code": "de", "name": "Deutsch"}`.
3. Commit. The language appears in the launcher (Settings → Choose language) after a restart.

## Updating the files

When the launcher gets new strings, regenerate the files from the launcher sources:

```
slac-cli translations export <folder>
```

and copy the **new keys** into the files here (do not overwrite translations edited in this repository).

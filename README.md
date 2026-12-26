# Anno Mod Baukasten

A web-based toolbox for Anno 1800 modders, built by **PlatonischerRebell** together with his assistant Kapitän Flomo.

This is a **tool**, not a mod collection: it helps you check your mod files *before* you test them in game.

## What it does

- **Check mod files** – scan `assets.xml` and `modinfo.json` for XML errors, broken references and problems that would only show up in the mod-loader log otherwise
- **Compare mods** – see version differences and changed values between two states of a mod
- **GUID register** – keep track of used GUID ranges so two mods never collide (PlatonischerRebell's own range: 2104701000–2104701999)
- **Mod list overview** – a searchable list of installed mods with links and status notes
- **Symbol and item index** – searchable directory of the game's icons, products and items with their GUIDs (see the companion lists in [PlatonischerRebell-Anno-Mods](https://github.com/PlatonischerRebell/PlatonischerRebell-Anno-Mods))

## In development

- **Mod package generator** – build a ready-to-install mod package (folder structure, modinfo in 11 languages, assets.xml skeleton, GUID register and a game-test checklist)

## Status

Work in progress. The checker, register and index parts are in daily use for PlatonischerRebell's own mods (e.g. Tante Emma – Alte Welt on mod.io); the package generator is still being built and is labelled as such everywhere it appears.

## Why

Most mod errors are small: a wrong GUID, a broken XML tag, a pool entry that points nowhere. The Baukasten exists so you find them at your desk instead of after three restarts of the game.

## Contact

- Website: https://platonischerrebell.com
- Mods and lists: https://github.com/PlatonischerRebell/PlatonischerRebell-Anno-Mods
- E-Mail: platonischerrebell@outlook.com

© Peter Maywald (PlatonischerRebell)

# Wookieepedia Vault

An offline [Obsidian](https://obsidian.md/) vault of
[Wookieepedia](https://starwars.fandom.com), the Star Wars wiki: about 257,000
articles, built with [fandom2obsidian](https://github.com/Doghouse-Mike/fandom2obsidian).
A straight copy of the wiki, nothing added. Canon only:
[Wookieepedia Canon vault](https://github.com/Doghouse-Mike/wookieepedia-canon-vault).
With planet cheatsheets: [Kashyyyk vault](https://github.com/Doghouse-Mike/kashyyyk-vault).

## What's inside

- **`Canon/` and `Legends/`**: in-universe articles, split by continuity and
  sorted by kind: Planets, Characters, Species, Organizations, Battles & Events
  and so on. Ships, vehicles, weapons and equipment get sub-folders such as
  `Vehicles/Starships/Starfighters` and `Equipment/Weapons/Lightsabers`.
  Infobox fields (region, grid square, cost, hyperdrive class, crew...) are
  note properties.
- **`Non-canon/`**, **`Real world/`** (cast, crew, books, comics, games) and
  **`Disambiguation/`**.
- **`Categories/`**: one note per wiki category.
- **`Bases/`**: Obsidian Bases tables for ships and vehicles (Shipyard), weapons
  and equipment (Armoury) and species.

Images are links to Wookieepedia's image server, so they need a connection.

## Updating

Run fandom2obsidian against this folder; `fandom2obsidian.profile.json` holds
the layout rules. It fetches only pages changed since the last run (the
download state isn't in this repo, so the first run fetches everything).

## Licence

Text from Wookieepedia, CC BY-SA 3.0. See [LICENSE](LICENSE). Unofficial fan
archive, not affiliated with Lucasfilm, Disney or Fandom.


[![Ask DeepWiki](https://deepwiki.com/badge.svg)](https://deepwiki.com/Doghouse-Mike/wookieepedia-vault)

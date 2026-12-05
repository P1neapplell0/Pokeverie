# 🌍 Help Translate Pokéverie

First and foremost, I want to extend my deepest gratitude to every contributor who's willing to help translate this modpack. Your efforts are what make this project accessible to players worldwide, breaking down language barriers and bringing our community closer together.

## 📝 Where to Translate

| Location | What it contains |
| --- | --- |
| [Core mod language files](./src/main/resources/packs/i18n/assets/pokeverie/lang/) | NPC dialogue, player choices, main quests, Legendary Pokémon commissions, in-game guides, menus, and notifications. Start here for most languages. |
| [Simplified Chinese and US English](./src/generated/resources/packs/i18n/assets/pokeverie/lang/) | The final in-game files for `zh_cn.json` and `en_us.json`. Use Chinese for meaning and context. English corrections submitted here also need to be carried back into the [core project](https://github.com/P1neapplell0/Pokeverie-Core) so they survive data generation. |

## 📦 Resource Packs and Mod Text

| Location | Purpose |
| --- | --- |
| [`i18n`](./src/main/resources/packs/i18n/assets/) | Pokéverie's primary localization pack. It also contains custom NPC dialogue (BCA), nature and stat labels (Cobblemon), food effects (CobbleCuisine), Hoopa's Ring (CobbleSafari), structure names and compass text (Explorer's Compass), selected relic descriptions (Legendary Monuments), and Yoyo's Pendant (Mega Showdown). |
| [`zh_translation`](./src/main/resources/packs/zh_translation/assets/) | Chinese translations for bundled mods, including menus, settings, tooltips, and localized Patchouli book pages. |
| [`custom_arceus_legendary`](./src/main/resources/packs/custom_arceus_legendary/assets/cobblemon/lang/) | Chinese names and move descriptions for Pokéverie's custom Legendary Arceus. |
| [Legendary Monuments NPC dialogue](./src/main/resources/assets/lmcn/lang/) | Dialogue and player choices for Legendary Monuments encounters, including Calyrex. |
| [Cobblemon Smartphone](./src/main/resources/assets/cobblemon_smartphone/lang/) | Pokéverie-specific messages about app SD cards and installation at the Lapilaz City phone shop. |

## ✍️ Translation Guidelines

- Use Simplified Chinese as the source for meaning. Read related dialogue, player choices, and quest objectives together so the translation fits the scene.
- In English, use **Yoyo** for 小瑶, **Professor** for 博士, **Professor P1nero** for 大菠博士, and **Lapilaz City** for 琉璃市. Use established Pokémon names for species, moves, and items in your target language.
- Keep translation keys, placeholders such as `%s` and `%1$s`, escaped line breaks such as `\n`, and formatting codes such as `§7` intact. Edit the JSON values and save the file as UTF-8.
- Keep menu labels and player choices short enough to fit in game. When reporting an issue, include the locale, key, and scene where it appears.

## 🤝 Contributing

Open a pull request with the language and sections you edited. If you'd like to be credited, include your preferred display name in the pull request. Thank you for helping more players enjoy Pokéverie!

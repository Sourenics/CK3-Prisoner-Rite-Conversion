<p align="center"><img src="mod/prisoner_rite_conversion/thumbnail.png" width="256" alt="Prisoner Rite Conversion"></p>

# Prisoner Rite Conversion

A Crusader Kings III mod that lets you demand that a prisoner convert to your rite in exchange for their freedom. In vanilla, the **Demand Conversion** condition of **Release from Prison** only appears for prisoners of another faith, and landed rulers must be your vassals. A prisoner who shares your faith but follows another rite, such as a foreign archbishop you have abducted, cannot be asked to change rite at all. This mod adds a **Demand Rite Conversion** condition for them, whoever they are.

- **Game version:** 1.21.x
- **Mod version:** 1.0.0
- **Author:** [Sourenics](https://github.com/Sourenics)
- **Steam Workshop:** [Prisoner Rite Conversion](https://steamcommunity.com/sharedfiles/filedetails/?id=3850835920)

## Features

- **New release condition: Demand Rite Conversion.** It appears when you release a prisoner who follows your faith but another rite. Vassals, foreign rulers, prelates and courtiers can all be asked: unlike the vanilla Demand Conversion, it is not limited to your vassals.
- **Prisoners of another faith work as in vanilla.** The vanilla Demand Conversion condition and its requirements are unchanged; the new condition never appears for them.
- **Same exclusions as the vanilla conversion.** The Head of Faith, the master of a holy order and characters who never convert cannot be asked. Your rite must accept converts.
- **What happens if they accept:**
  - The prisoner converts to your rite, together with their AI spouses at your court or theirs (or vassals of either of you) and the AI relatives at their court who share your faith, the same relatives the vanilla conversion takes along.
  - Conversion has the vanilla consequences of any forced conversion: adult converts lose piety, and the less they know your rite, the more piety and stress it costs them.
  - The prisoner gets the vanilla opinion penalty for having their conversion demanded.
  - The rite of their counties does not change.
- **When the AI accepts.** As in vanilla, the prisoner wants freedom. The religious penalty is half the vanilla one for converting faith (the same as the vanilla value for an astray faith), since both rites belong to the same faith. A prisoner who would be more spiritually fulfilled in your rite is more willing (+25), and less willing if they are already more fulfilled in theirs (−25). A Head of Rite is reluctant to abandon the rite they lead: the vanilla penalty for releasing them with conditions (−120) is halved (−60) when you demand rite conversion, so one with little zeal or less fulfilled by their rite can accept, while a very zealous one still refuses. If they convert, their old rite gets a new Head of Rite.
- **Players only.** The AI never uses the new condition, so it does not start changing rites on its own.

### Languages

The new texts are in English and Spanish; players using any other game language see them in English. Translations are welcome: open an [issue](../../issues/new/choose) or post them on the Steam Workshop page.

## Installation

### Steam Workshop

Subscribe on the Steam Workshop page and enable the mod in the Paradox launcher.

### Manual

1. Download this repository (green **Code** button → **Download ZIP**).
2. Copy the contents of the `mod/` folder (`prisoner_rite_conversion/` and `prisoner_rite_conversion.mod`) into:
   - **Windows:** `Documents/Paradox Interactive/Crusader Kings III/mod/`
   - **Linux:** `~/.local/share/Paradox Interactive/Crusader Kings III/mod/`
   - **macOS:** `~/Documents/Paradox Interactive/Crusader Kings III/mod/`
3. Enable **Prisoner Rite Conversion** in the Paradox launcher.

## Compatibility

- No DLC required.
- Overrides one vanilla object, the `release_from_prison_interaction` character interaction (single-object override in `common/character_interactions/zzz_prc_release_from_prison.txt`). The rest of `00_prison_interactions.txt` is untouched. Every change is marked `[PRC]` in the file.
- Not compatible without a patch with other mods that change Release from Prison, for example **Consolidation of Power: Feudal Improvement**. With both enabled, only one version of the interaction works.
- Can be added to an existing save and removed at any time.

## Reporting bugs

Please open an [issue](../../issues/new/choose) using the **Bug report** template. To be able to fix the problem we need:

1. **The `error.log` file** from the session where the problem happened:
   - **Windows:** `Documents/Paradox Interactive/Crusader Kings III/logs/error.log`
   - **Linux:** `~/.local/share/Paradox Interactive/Crusader Kings III/logs/error.log`
   - **macOS:** `~/Documents/Paradox Interactive/Crusader Kings III/logs/error.log`

   The log is overwritten every time the game starts, so copy it right after the problem happens, before launching the game again. Ideally, reproduce the problem in a session with **only Prisoner Rite Conversion enabled**.
2. **The game version** (shown in the main menu, for example 1.21.1) and **the mod version**.
3. **Your active DLCs** and **your full mod list in load order**.
4. **Your faith and rite and the prisoner's**, who the prisoner is, and which release conditions you picked.
5. **Screenshots** of the release window, if possible.

## Credits

Idea and testing by Sourenics.

## License

**Prisoner Rite Conversion** © 2026 Sourenics, licensed under [Creative Commons Attribution-ShareAlike 4.0 International (CC BY-SA 4.0)](https://creativecommons.org/licenses/by-sa/4.0/).

Forks, translations and alternative versions are welcome, provided that you:

- **Credit the original author** (Sourenics) and link to this repository.
- **Indicate the changes** you made.
- **Release your version under the same license** (CC BY-SA 4.0).

### Paradox Interactive content

Crusader Kings III and its content are © Paradox Interactive AB and are **not** covered by this license. This includes `common/character_interactions/zzz_prc_release_from_prison.txt`, which is a copy of the vanilla Release from Prison interaction with small changes by this mod. This project is an unofficial fan-made mod, not affiliated with or endorsed by Paradox Interactive. Like every CK3 mod, it must be distributed free of charge.
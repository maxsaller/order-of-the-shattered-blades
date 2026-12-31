![Order of the Shattered Blades, a wizard subclass for Baldur's Gate 3](cover.png)

# Order of the Shattered Blades

A BG3 wizard subclass specializing in armored combat, wielding an ancient blade from an order of warrior mages.

A wizard subclass that heavily reflavors the Bladesinger, based on a real homebrew class played at the table. The Order of the Shattered Blades takes the martial focus of the Bladesinger and dials it up to 11. Not perfectly balanced by any means and heavily adapted to work in BG3.

## Install

Quit the game, then:

```
git clone https://github.com/maxsaller/order-of-the-shattered-blades.git
cd order-of-the-shattered-blades
make install
```

Start the game, open the mod menu and turn on Order of the Shattered Blades. You only need to do that once.

| Command | What it does |
| --- | --- |
| `make install` | Copies the mod into the game's Mods folder |
| `make update` | Gets the latest version and replaces the old one |
| `make uninstall` | Removes the mod. Turn it off in the mod menu first |
| `make where` | Shows which Mods folder will be used |

The Mods folder is found automatically, for both the native Linux version and Proton, in any Steam library. If you have both, the one you played last is used. To choose the folder yourself:

```
make install BG3_DIR="/path/to/Baldur's Gate 3"
```

On Windows, copy `ShatteredBlades.pak` to `%LOCALAPPDATA%\Larian Studios\Baldur's Gate 3\Mods`.

## What you need

- Mystra's Spells and 5.5e Spells
- UnlockLevelCurve, which lets you go past level 12

The mod lists all three as dependencies, and they are in the in-game mod menu. Script Extender is not needed.

## Auderas

*This blade came to you unexpectedly. Your bond with it shall endure for the ages. You feel something stirring within.*

A finesse rapier that answers your call when you use Song of the Blades and stays for 10 turns. With **Fleche**, you can throw it at an enemy up to 30 ft away and have it return to your hand. Each throw costs one attack.

| Level | Song of the Blades | Auderas |
| --- | --- | --- |
| 2 | +1 AC and CON saves, +10 ft, 2 uses | 1d8 piercing + 1d8 psychic |
| 6 | +2, +10 ft, 3 uses | +1 to attack and damage |
| 10 | +3, +15 ft, 4 uses | 2d8 psychic |
| 14 | +4, +15 ft, 5 uses | +2 to attack and damage |
| 18 | +5, +20 ft, 6 uses | 3d8 psychic |
| 20 | No change | +3 to attack and damage |

The Song also gives advantage on Acrobatics. Its uses come back on a long rest.

## Features

### Level 2
- **Song of the Blades:** call Auderas to your hand and gain the bonuses above. Needs an empty off-hand, and doesn't work in medium or heavy armor.
- **Shattering Grasp:** as a bonus action, make a spell attack for 1d6 necrotic damage and heal for the damage dealt. Uses equal to your proficiency bonus per short rest.
- **Order Training:** proficiency with light armor, longswords, rapiers and Performance.

### Level 6
- **Extra Attack:** two attacks per action.
- **Song of the Blades Improved** and **Shattering Grasp Improved** (2d6).
- **Order Conditioning:** +1 max HP at this level and each one after it.

### Level 10
- **Song of the Blades Greater** and **Shattering Grasp Greater** (3d6).
- **Wound Transference:** when an enemy damages you, use your reaction to halve it. If they fail an Intelligence save, they take the damage you avoided. Uses equal to your proficiency bonus per long rest.

### Level 14
- **Song of the Blades Mastered** and **Shattering Grasp Mastered** (4d6).
- **Order Conditioning Improved:** +2 max HP per level instead of +1, starting at this level.

### Level 18
- **Song of the Blades Perfected** and **Shattering Grasp Perfected** (5d6).
- **Master of the Order:** proficiency with medium armor, and Song of the Blades works while you wear it.

### Level 20
- **Extra Attack 2:** three attacks per action.
- **Auderas Awakened:** Auderas has a +3 bonus to attack and damage.
- **Wound Transference Perfected:** you take no damage. The enemy takes all of it on a failed save, or half on a success.

## Good to know

- The mod menu shows no picture or description for mods installed this way. The subclass itself has all its art and text.
- Respec your wizard at Withers if you add the mod to an existing save.
- The level-up screen doesn't show the extra HP from Order Conditioning until you finish leveling. Your character sheet has the right number.
- Song of the Blades and Shattering Grasp get new buttons at levels 6, 10, 14 and 18, which replace the old ones.

## Credits

Credit to CALAMITY PUNK PUBLISHING for collaboration on the subclass.

## License

Copyright (c) 2026 Max Saller

- **The mod, its text and its art:** [CC BY-NC-SA 4.0](LICENSE). You can share and adapt them if you give credit, don't use them commercially, and share your version under the same license.
- **The install scripts** (`install.sh` and `Makefile`): [MIT](LICENSE-MIT).

These licenses cover only original work in this repository. Baldur's Gate 3 belongs to Larian Studios, and Dungeons & Dragons to Wizards of the Coast.

Order of the Shattered Blades is unofficial Fan Content permitted under the [Fan Content Policy](https://company.wizards.com/en/legal/fancontentpolicy). Not approved/endorsed by Wizards. Portions of the materials used are property of Wizards of the Coast. ©Wizards of the Coast LLC.

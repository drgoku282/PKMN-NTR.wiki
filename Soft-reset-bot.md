This script will trigger a battle against a Legendary Pokémon and soft-reset the game when it does not comply with a set or user selected characteristics such as Nature or IV's.

# Usage

1. Start PKMN-NTR with InputRedirection as normal.
2. Put your character in front of the battle you want to trigger.
3. Open the PSS menu, identify the screen where the PSS Settings button can be pressed. See the pictures below for reference.
4. Input the filters that will determine a soft-reset.
5. Press the Run button.
6. The bot will activate the battle and soft-reset if the pokémon does not comply with the selected filters.
7. Wait until a soft-reset produces the desired pokémon.

![Mirage Spot Pokémon](http://www.serebii.net/omegarubyalphasapphire/uxie-ow.jpg)
![PSS Menu 2](http://cdn.bulbagarden.net/upload/a/a2/PSS_menu_2.jpg)

## Types of soft-reset

- Mirage Spot: Heatran, Uxie, Mesprit, Azelf, Cobalion, Terrakion, Virizion, Reshiram, Zekrom, Kyurem, Raikou, Entei, Suicune, Cresselia.
- Regular: Xerneas, Yveltal, Zygarde, Articuno, Zapdos, Moltres. Groudon, Kyogre, Regirock, Regice, Registeel, Rayquaza, Deoxys (in Sky Pillar), Latias (OR), Latios (AS). **Not yet implemented**
- Walk: Regigigas, Lugia, Ho-Oh. **Not yet implemented**
- Sky: Dialga, Palkia, Giratina, Tornadus, Thundurus, Landorus. **Not yet implemented**
- Southern Island: Latias (AS), Latios (OR). **Not yet implemented**

# Notes

- **Currently, this only works in ORAS**
- You can filter pokémon by Nature, Hidden Power type, IV's and Shininess.
- If you don't care about Nature or Hidden Power, leave it blank.
- The IVs represent the minimum desired value for that IV, for example if you set it to 0, all values will pass, if you set it to 30, only pokémon with an IV of 30 or 31 will pass.
- Be careful when using the Hidden Power and the IV feature at the same time, for example, don't ask for all stats having a IV of 31 and a Hidden Power other than Dark. Other example: Ask for Hidden Power Fighting when the Pokémon has three IV's set to 31. As these conditions are impossible to met, the bot will soft reset endlessly until you stop it.
- The Shiny checkbox will alter the behavior of the filters:
  - If the checkbox is active... (Means Required)
    - And the Pokémon is shiny: Check the other filters, then decide if soft-reset.
    - And the Pokémon is not shiny: Soft-reset.
  - If the checkbox is not active.. (Means Don't care)
    - And the Pokémon is shiny: The bot will stop regardless of the other filters.
    - And the Pokémon is not shiny: Check the other filters, then decide if soft-reset.
- Remember to use a Pokémon with the Synchronize ability and the desired nature to speed up the process.

## Untested features

- None, so far.

## Known issues
- The loading of the game it's still time-based, because the reconnection is moved after the game is loaded.
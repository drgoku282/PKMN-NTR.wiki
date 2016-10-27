This script will trigger a battle against a Legendary Pokémon or talk to the Mystery Gift lady and soft-reset the game when the found pokémon it does not comply with a set or user selected characteristics such as Nature or IV's.

# Usage

1. Start PKMN-NTR with InputRedirection as normal.
2. Put your character in front of the encounter you want to trigger.
3. Open the PSS menu, identify the screen where the PSS Settings button can be pressed. See the pictures below for reference.
4. Input the filters that will determine a soft-reset.
5. Press the Run button.
6. The bot will activate the battle and soft-reset if the pokémon does not comply with the selected filters.
7. Wait until a soft-reset produces the desired pokémon.
8. If the bot breaks (except for black screen issue) you can resume the bot by skipping the "Disable PSS" section and will trigger the encounter automatically).

![Mirage Spot Pokémon](http://www.serebii.net/omegarubyalphasapphire/uxie-ow.jpg)
![PSS Menu 2](http://cdn.bulbagarden.net/upload/a/a2/PSS_menu_2.jpg)

## Types of soft-reset

- **Mirage Spot:** Heatran, Uxie, Mesprit, Azelf, Cobalion, Terrakion, Virizion, Reshiram, Zekrom, Kyurem, Raikou, Entei, Suicune, Cresselia. _Before starting:_ Make sure you're in front of the hole. Also check your items and lead pokémon before starting.
- **Regular:** Xerneas, Yveltal, Zygarde, Articuno, Zapdos, Moltres. Groudon, Kyogre, Regirock, Regice, Registeel, Rayquaza, Deoxys (in Sky Pillar), Latias, Latios. _Before starting:_ Make sure you're in front of the hole. Also check your items and lead pokémon before starting.
- **Event:** Any pokémon that the Mystery Gift Lady gives to you. _Before starting:_ Make sure you're in front of the Lady at the Pokémon Center, also you must only have one pokémon in your party. The bot will reset the game (soft-reset #0) immediately after disabling PSS for initializing the the party data in the RAM, so the received event is always in the same position.
- **Walk:** Regigigas, Lugia, Ho-Oh. _Not yet implemented._
- **Sky:** Dialga, Palkia, Giratina, Tornadus, Thundurus, Landorus. _Not yet implemented._

# Notes

- You can filter pokémon by Nature, Hidden Power type, IV's, Ability, Gender and Shininess.
- If you don't care about Nature, Ability or Hidden Power, leave it blank.
- The gender is controlled by the button located right of the Nature field, you can click it to toggle between male / female and any gender.
- The IVs represent the minimum desired value for that IV, for example if you set it to 0, all values will pass, if you set it to 30, only pokémon with an IV of 30 or 31 will pass.
- Be careful when using the Hidden Power and the IV feature at the same time, for example, don't ask for all stats having a IV of 31 and a Hidden Power other than Dark. Other example: Ask for Hidden Power Fighting when the Pokémon has three IV's set to 31. As these conditions are impossible to met, the bot will soft reset endlessly until you stop it.
- When using the event mode, be careful with your requests, most event pokémon has its Shininess defined in the Wonder Card, this also applies sometimes for all other fields, check the event information before starting.
- The Shiny checkbox will alter the behavior of the filters:
  - If the checkbox is active... (Means Required)
    - And the Pokémon is shiny: Check the other filters, then decide if soft-reset.
    - And the Pokémon is not shiny: Soft-reset.
  - If the checkbox is not active.. (Means Don't care)
    - And the Pokémon is shiny: The bot will stop regardless of the other filters.
    - And the Pokémon is not shiny: Check the other filters, then decide if soft-reset.
- Remember to use a Pokémon with the Synchronize ability and the desired nature to speed up the process for non-event pokémon.

## Untested features

- Nothing, so far.

## Known issues
- **This bot may break at random in a black screen after a soft-reset**, this problem seems to be from NTR itself and can't be fixed.
- The loading of the game it's still time-based, because the reconnection is moved after the game is loaded.
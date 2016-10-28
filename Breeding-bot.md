This script will start producing eggs from the day care and depositing them in the PC, stopping under certain rules according to the mode selected.

# Usage
1. Start PKMN-NTR with InputRedirection as normal.
2. Deposit the parent pokémon in the Day Care.
3. Make sure you only have one pokémon in your party.
4. Stand in front (ORAS) / right (XY) of the Day Care Man. See the pictures below for reference.
5. Select a mode and input the necessary information.
6. If you are breeding in ORAS, and changed the position of the Organize Boxes with Lanette, change it on the program (Make sure Top is checked). Also select the appropriate Day Care which will be used. XY players can ignore these settings.
7. Press the Run button.
8. Wait until the bot finishes.

![XY Daycare](http://i.imgur.com/Rdfz740.png) ![ORAS Daycare 1](http://i.imgur.com/JcbKlsu.png) ![ORAS Daycare 2](http://i.imgur.com/4txXHyO.png)

## Modes

1. **Simple:** This mode will start producing the selected amount of eggs and ignore any other filters.
2. **Filter:** This mode produces eggs until one matches all the selected filters. _Not yet implemented._
3. **TSV:** This mode produces eggs until it finds an egg whose ESV matches with list of TSV previously defined. _Not yet implemented._

# Notes

- After a bot stop, if your 3DS buttons and/or touch screen doesn't work, just send any command from the Controls tab to fix them.
- In all modes you can select a maximum number of eggs to produce.
- Make sure you have enough space to deposit these eggs. The program will skip non-empty spaces and deposit the egg in the next available empty space.
- The bot will assume you have unlocked all 31 boxes in the PC.
- You can filter eggs by Nature, Hidden Power type, IV's, Ability, Gender and Shininess.
- - If you don't care about Nature, Ability, Gender or Hidden Power, leave it blank.
- The IVs represent the minimum desired value for that IV, for example if you set it to 0, all values will pass, if you set it to 30, only pokémon with an IV of 30 or 31 will pass.
- Be careful when using the Hidden Power and the IV feature at the same time, for example, don't ask for all stats having a IV of 31 and a Hidden Power other than Dark. As this condition is impossible to met, the bot will keep producing eggs until the maximum number of eggs is reached.
- Also, check that Ability / Gender / IV's for the egg are possible.
- Remember to use the Destiny Knot and Everstone for quicker results if using filters. Also remember that the chance of getting eggs increases if you have the Oval Charm, or breed pokémon with different OT's.

## Untested features.
- Nothing, so far.

## Known issues.
- Due Wi-Fi and NTR communication lag, precise movement is done without the standard checks in order to be fast and avoid moving more than one space each time.
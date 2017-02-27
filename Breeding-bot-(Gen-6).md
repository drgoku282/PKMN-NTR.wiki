This script will start producing eggs from the day care and depositing them in the PC, stopping under certain rules according to the mode selected.

# Usage
1. Start PKMN-NTR with InputRedirection as normal.
2. Deposit the parent pokémon in the Day Care.
3. Make sure you have only **one** pokémon in your party.
4. Stand in front of the Day Care Man. See the pictures below for reference.
5. In the _Tools_ tab, click on the _Breeding Bot_ button.
6. Select a mode and input the necessary information.
7. If you are breeding in ORAS, and changed the position of the Organize Boxes with Lanette, change it on the program (Make sure Top is checked). Also select the appropriate Day Care which will be used.
8. Press the Run button.
9. Wait until the bot finishes.

![XY Daycare](http://i.imgur.com/eXhb3ez.png) ![ORAS Daycare 1](http://i.imgur.com/JcbKlsu.png) ![ORAS Daycare 2](http://i.imgur.com/4txXHyO.png)

## Modes
1. **Simple:** This mode will start producing the selected amount of eggs and ignore any other filters.
2. **Filter:** This mode produces eggs until one matches all the selected [filters](https://github.com/drgoku282/PKMN-NTR/wiki/Filters).
3. **ESV/TSV:** This mode produces eggs until it finds an egg whose ESV matches with a list of TSV previously defined.

# Notes
- After a bot stop, if your 3DS buttons and/or touch screen doesn't work, just send any command from the Controls tab to fix them.
- Modes are independent of each other. ESV/TSV mode will ignore filters. Filter mode will ignore TSV/ESV list.
- In all modes you can select a maximum number of eggs to produce.
- Make sure you have enough space to deposit these eggs. The program will skip non-empty spaces and deposit the egg in the next available empty space.
- The bot will assume you have unlocked all 31 boxes in the PC.
- In the Simple and Filter modes, you can have a list of the ESV's produced by the program by checking "Read ESV after deposit". You can save it in a file called "ESVlist6.csv" located inside the "Bot" folder.
- To use the ESV/TSV feature, input the desired TSV to find in the numeric box and click the "Add" button for moving it to the list. You can save or load the list in/from a file called "TSVlist6.csv" located inside the "Bot" folder.
- The "Quick Breed" option, sets a flag in the game so an egg is always available and collects it inmediately.
- Remember to use the Destiny Knot and Everstone for quicker results if using filters. Also remember that the chance of getting eggs increases if you have the Oval Charm, or breed pokémon with different OT's.

## Untested features.
- Nothing, so far.

## Known issues.
- Due Wi-Fi and NTR communication lag, precise movement is done without the standard checks in order to be fast and avoid moving more than one space each time.
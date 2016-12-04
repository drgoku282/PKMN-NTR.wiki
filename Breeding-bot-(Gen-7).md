This script will start producing eggs from the day care and depositing them in the PC, stopping under certain rules according to the mode selected.

# Usage
1. Start PKMN-NTR with InputRedirection as normal.
2. Deposit the parent pokémon in the Pokemon Nursery at Painola Ranch.
3. Make sure you only have one pokémon in your party.
4. Stand in front of the Pokémon Breeder. See the picture below for reference.
5. Select a mode and input the necessary information.
6. Press the Run button.
7. Wait until the bot finishes.

![Breeding Bot Gen 7](http://i.imgur.com/IzWn1N3.png)

## Modes
1. **Simple:** This mode will start producing the selected amount of eggs and ignore any other filters.
2. **Filter:** This mode produces eggs until one matches all the selected [filters](https://github.com/drgoku282/PKMN-NTR/wiki/Filters).
3. **ESV/TSV:** This mode produces eggs until it finds an egg whose ESV matches with a list of TSV previously defined.

# Notes
- After a bot stop, if your 3DS buttons and/or touch screen doesn't work, just send any command from the Controls tab to fix them.
- Modes are independent of each other. ESV/TSV mode will ignore filters. Filter mode will ignore TSV/ESV list.
- In all modes you can select a maximum number of eggs to produce.
- Make sure you have enough space to deposit these eggs. The program will skip non-empty spaces and deposit the egg in the next available empty space.
- The bot will assume you have unlocked all 32 boxes in the PC.
- In the Simple and Filter modes, you can have a list of the ESV's produced by the program by checking "Read ESV after deposit". You can save it in a file called "ESVlist.csv" located inside the "Bot" folder.
- To use the ESV/TSV feature, input the desired TSV to find in the numeric box and click the "Add" button for moving it to the list. You can save or load the list in/from a file called "TSVlist.csv" located inside the "Bot" folder.
- This bot will write a value in the RAM so an Egg is always available when talking to the Nursery Lady. This is similar to the Quick Breed mode in the Gen 6 bot. The regular method for wakling until an egg is found will not be supported because the movement control is a lot harder than in in Gen 6 due the lack of a grid.
- Remember to use the Destiny Knot and Everstone for quicker results if using filters.

## Untested features.
- Nothing, so far.

## Known issues.
- This program will try to move as consistent as possible, but as this games doesn't have a grid for movement, and the communication lag, is hard to have exact movements using the Control Stick, so this bot may break at any time due being in a bad position.
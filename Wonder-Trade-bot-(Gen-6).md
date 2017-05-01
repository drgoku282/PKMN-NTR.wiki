# Introduction
This script will try Wonder Trade the amount of Pokémon in the "# trades" box, starting from the selected box and slot number. Any empty slot will be ignored but still counted towards the total of trades. The information of the Pokémon which will be traded and the received Pokémon will appear in the Edit tabs.

# Usage

1. Start PKMN-NTR with InputRedirection as normal.
2. Determine the Pokémon that will be Wonder Traded, you'll need their box, slot and the amount of Pokémon that will be sent.
3. Enter the desired options for the bot on the other fields.
4. Open the PSS menu, identify the screen where the Wonder Trade button can be pressed. See the picture below for reference.
5. Click on the Run button.
6. Wait until the Finished message appears.

![PSS Menu 1](http://cdn.bulbagarden.net/upload/4/46/PSS_menu_1.jpg)

## Options
- **Pokémon source**:
  - _PC Boxes_: The bot will trade Pokémon from the boxes on your game.
  - _Wonder Trade Folder_: When you run the bot a folder called "Wonder Trade" is created, if you put some .pk6 files inside, it the program will read them and write them to the game to Trade. This will loop through all valid files it finds.
  - _WT Folder (Random)_: Same as above, but every time, it will select a .pk6 file in the "Wonder Trade folder" at random.
- **After trading**: None of the following features are enabled when the bot is running on endless mode.
  - _Dump Boxes_: This will dump all the boxes in the game in a file inside the "Wonder Trade" folder with a similar name as the backup. This option doesn't affect or is affected by the other three.
  - _Do nothing_: The name explains everything.
  - _Restore backup_: This will restore all the boxes using the backup done when the bot was started.
  - _Delete traded Pokémon_: All obtained Pokémon will be deleted from the PC.
- **Run endlessly**: When the trades count reaches zero, it will reset all fields to the values they had when the bot was started, the only way to stop in this mode is using the "Stop Bot" button or a bot crash. The _After trading_ options are unavailable in this mode.

# Notes

- This bot will assume that you've unlocked all 31 boxes on your game. If you haven't, unlock Box 30 and avoid giving the bot instructions for trading Pokémon from that box.
- Empty spaces will be skipped by the application but still counted towards the total.
- A backup of your boxes is created every time this bot is stared. It will be stored inside the "Wonder Trade" folder. The filename contains a time stamp with the following format: "WTBefore-YYYYMMDDHHMMSS.ek6".

## Untested features
- Nothing, so far.

## Known issues
The bot will break in the following situations:
- The received Pokémon has the same PID as the one you're sending (Extremely unlikely).
- Communication errors, of any kind.
- The Pokémon cannot be traded due special ribbons or being illegal. It's up to the user to make sure their Pokémon can be traded.
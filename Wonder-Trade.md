# Introduction
This script will try Wonder Trade the amount of pokémon in the "# trades" box, starting from the selected box and slot number. Any empty slot will be ignored but still counted towards the total of trades. The information of the Pokémon which will be traded and the received pokémon will appear in the Edit tabs. **You can stop this bot by pressing the "Disconnect" button, restart the application afterwards.**

# Usage

1. Start PKMN-NTR with InputRedirection as normal.
2. Test the remote input using the Controls tab.
3. Determine the Pokémon that will be Wonder Traded, you'll need their box, slot and the amount of Pokémon that will be sent.
4. Open the PSS menu, identify the screen where the Wonder Trade button can be pressed. See the picture below for reference.
5. In the Wonder Trade tab, fill the data.
6. Click on the Run button.
7. Wait until the Finished message appears. **Don't touch the application or your 3DS while the bot is active.**
8. If you need to stop the bot, you can press the Disconnect button, close the application or go to the Home Menu on your 3DS, close and restart PKMN-NTR afterwards.

![PSS Menu 1](http://cdn.bulbagarden.net/upload/4/46/PSS_menu_1.jpg)

# Notes

- **This bot is in early stages so it might break at any moment, keep an eye on the screen**
- The bot is time-based, so inputs might get lost sometimes, breaking the bot.
- Using a New 3DS and enabling the faster processor speed with the L2 cache can reduce the probability of bot breaking.
- This bot will assume that you've unlocked all 31 boxes on your game. If you haven't, unlock Box 30 and avoid giving the bot instructions for trading Pokémon from that box.
- If you press the "Disconnect" button while the bot is running, the application might crash, don't worry, this is unharmful, just start the application again.

# Untested features
- Handling of "No trade partner was found..." message.
- Handling of received Pokémon that evolves after the trade.

# Known issues
The bot will break in the following situations:

- It loses the timing for button/screen inputs due random lag/saving time/Wi-Fi traffic. Can't be fixed until a way to read the screen is found.
- The bot tries to send a un-tradeable Pokémon, including eggs, hacked and event Pokémon. Can't be fixed until a way to read the screen is found.
- The received pokémon is a Clamperl holding a Deep Sea Scale. Deep Sea Tooth is handled. Will be fixed on a future release.
- You trade a Shelmet or a Karrablast for the other one. Will be fixed on a future release.
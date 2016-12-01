# Introduction
This script will try Wonder Trade the amount of pokémon in the "# trades" box, starting from the selected box and slot number. Any empty slot will be ignored but still counted towards the total of trades. The information of the Pokémon which will be traded and the received pokémon will appear in the Edit tabs.

# Usage

1. Start PKMN-NTR with InputRedirection as normal.
2. Determine the Pokémon that will be Wonder Traded, you'll need their box, slot and the amount of Pokémon that will be sent.
3. Go to Festival Plaza and connect to Internet.
4. If you want to collect Festival Coins after the trade, activate the checkbox and stand next to your trading partner inside the castle. See the pictures below for reference.
4. Click on the Run button.
5. Wait until the Finished message appears.

![Top Screen](http://i.imgur.com/w0wYF08.png)
![Bottom Screen](http://i.imgur.com/kk2pjf3.png)

# Notes

- This bot will assume that you've unlocked all 32 boxes on your game.
- Empty spaces will be skipped by the application but still counted towards the total.

## Untested features
- Handling of time-out.

## Known issues

- If you decide to collect Festival Coins after the trade, the bot will stop every time your Festival Plaza gains a level, due a different event happening every time your Plaza levels up, the handling cannot be automated.
- Also sometimes the bot fails to talk with the NPC or he/she doesn't give any FC.

The bot will break in the following situations:
- Communication errors.
- You receive a pokémon that evolves via trading, the bot can't handle when the evolved pokémon learns a new move.
- The received pokémon has the same PID as the one you're sending.
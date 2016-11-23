# Frequently Asked Questions

Here is a list of common questions that users have and their answers. Please read this page before asking questions.

***

**_What is this application?_**

PKMN-NTR is real-time memory editing program for pokémon games in the Nintendo 3DS. In other words, is a mini-PKHeX that runs in-game. It also has a couple of bots capable of Wonder Trading pokémon or Breeding.

***

**_Which games are compatible?_**

- Pokémon X
- Pokémon Y
- Pokémon Omega Ruby
- Pokémon Alpha Sapphire
- Pokémon Sun (New Nintendo 3DS only)
- Pokémon Moon (New Nintendo 3DS only)

***

**_Why Generation 7 games work exclusively with a New Nintendo 3DS?_**

Because the games use the Extended Memory mode, which clears certain sections of the 3DS' RAM which are used by NTR. There is no workaround to this problem.

***

**_The program doesn't connect with the game, what can I do?_**

Make sure you started NTR and enabled the debugger. Also you must be online in-game (use the PSS or Festival Plaza). Also, you need to disable any other NTR features like cheats, plugins, NTR Viewer and InputRedirection Client on the PC.

***

**_Why the party cannot be edited?_**

The game handles the party data in a weird manner whenever the party members are switched. The slots that are shown in-game might not be the same as the ones in the memory, and writing to an incorrect slots might cause unexpected behavior, that's the reason the party editing has been disabled. However, if you know what you're doing, you can enable this function by modifying a value in the source code and recompiling it.

***

**_Can you add support for dumping data for the entire opponent team?_**

No. It can lead to cheating in online mode. It will never been implemented.

***

**_In Generation 7 games, why does the TID field not match with the ID shown in the Trainer Passport?_**

In fact, the TID/SID mechanics from older generations are still the same in the new games (including the ESV/TSV system). The value that is shown in the Trainer Passport is generated from these two values. Their usage in this application is the same as PKHeX, using two fields to change it, the value that will be shown in-game is displayed in a tooltip if you hover over the trainer's or the pokémon's TID/SID fields.

***

**_Why the bot stopped working suddenly?_**

Although there are lots of check to make the bot running as consistently as possible, the bot it's not perfect and can hang at any time, mostly due Wi-Fi communication lag. Your best bet is stop the bot and/or restarting the application and try again. If the error repeats frequently in the same situation, you should report it on GBATemp or by opening an issue in this site. Remember to keep the log if you're asked for it.

***

**_After I stopped a bot, the 3DS' buttons and/or touchscreen doesn't respond, but the game seems to be running fine, how can I fix this?_**

Do not worry, just send any command from the _Controls_ tab to fix them.

***

**_How can I make the bot stop asap? Sometimes the Stop Bot button takes several seconds to stop_**

Close the application, press the _Disconnect_ button and/or press the Home Button on your 3DS. The program might crash afterwards but it's harmless.

***

**_While using the Breeding bot, after a soft-reset the 3DS gets stuck on a black screen, can it be fixed?_**

No, it seems to be an error on NTR. The black screen can occur at any time, sometimes after a couple of soft-restes, some times it might be after thousands of them. Sadly it is something that might not be possible to be fixed.

***

**_Can you implement X feature?_**

Feel free to ask in GBATemp or by opening an issue in this site. However certain functions will not be implemented because they are impractical for the program.

***

**_When will the Breeding and Soft-reset bots work in Sun / Moon?_**

Short answer: Probably never. Long answer: Unfortunately, the NTR Debugger, in which is application is based of, only works in the Festival Plaza in online mode, making it useless for breeding and soft-resetting. Everything I've tried to make it work has failed. Not even the memory patch that allows the NTR Viewer work with Pokémon Sun / Moon works when I try to connect with the debugger or with this application. Until a workaround is found, the Breeding ans Soft-reset bots will not be available for Generation 7 games.

***

**_I found a bug in the program, how can I report it?_**

You can post a message in GBATemp or by open an issue in this site.
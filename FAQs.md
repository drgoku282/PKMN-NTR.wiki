# Frequently Asked Questions

Here is a list of common questions that users have and their answers. Please read this page before asking anything.

***

**_What is this application?_**

PKMN-NTR is a On-the-air (OTA) memory editing program for Pokémon games on the Nintendo 3DS. In other words, is a mini-PKHeX you can use while the game is running. It also has a some bots capable of automatically doing tasks such as Wonder Trade, Soft-resetting or Breeding.

***

**_Why not just use PKHeX?_**

PKMN-NTR allows changes while the game is running, which means you don't need to save, close the game, export the savegame, transfer the save file to your computer, etc. every time you want to view or edit something. And you will be able view data that isn't kept in a save file, such as wild Pokémon encounters or RNG seeds.

***

**_Does this program have any requirements.?_**

Yes, .NET Framework 4.6 is needed, Windows 10 users have it already installed with the OS, Windows Vista, 7 and 8 users can download it from [here](https://www.microsoft.com/en-us/download/details.aspx?id=48130).

***

**_Which games are compatible?_**

- Pokémon X (Ver. 1.5)
- Pokémon Y (Ver. 1.5)
- Pokémon Omega Ruby (Ver. 1.4)
- Pokémon Alpha Sapphire (Ver. 1.4)
- Pokémon Sun (Ver. 1.2)
- Pokémon Moon (Ver. 1.2)
- Pokémon Ultra Sun (Ver 1.1)
- Pokémon Ultra Moon (Ver 1.1)

Having the latest update is mandatory, otherwise the bots will not work. Virtual Console and Nintendo DS games will never be supported. There might be issues when using Generation 7 games in Old 3DS with NTR-Mode3.

***

**_Can I use this application with a Mac or Linux computer?_**

PKMN-NTR was designed in a Windows environment and I have only tested this application on a computer running Windows 10. However there are reports that it will run fine in a Mac/Linux computer using Mono, you can ask in [GBATemp](https://gbatemp.net/threads/pkmn-ntr-real-time-memory-editing-program-for-pok%C3%A9mon-games-wip.448588/) for help.

***

**_How can I inject a pokémon file in my computer to the game?_**

Just drag and drop the file onto the tabs, and use the Write or the Clone function.

***

**_Which files are supported?_**

* Decrypted single pokémon files: (.pk*)
* Encrypted single pokémon files: (.ek*)
* Mystery gift files: (.pgt, .pcd, .pgf, .wc*)

***

**_The program doesn't connect with the game, what can I do?_**

Make sure you started NTR and enabled the debugger and your IP is correct. Also you must be online in-game (use the PSS or Festival Plaza). Also, you need to disable any other NTR features like cheats, plugins, NTR Viewer and InputRedirection Client on the PC.

You can also try to connect during the Intro Cutscene, Main Title, Load Game screen or in the Home Menu while the game is open.

***

**_Which NTR version should I use?_**

As far I know, versions 3.2 through 3.6 will work, if you have problems feel free to ask. Remember that you must use Mode-3 to use PKMN-NTR with a Generation 7 game on an old 3DS.

***

**_Why the party cannot be edited?_**

At least in Generation 6, party data behavior in the ram is weird when the members are switched or when you deposit or withdraw pokémon from the PC. The slots that are shown in-game might not be the same as the ones in the memory, and writing to an incorrect slots might cause unexpected behavior, that's the reason the party editing has been disabled. However, if you know what you're doing, you can enable this function by starting the application from a command window with the "-party" argument.

***

**_Can you add support for dumping data for the opponent team in multiplayer?_**

No. We know how you will use it. It will never be implemented.

***

**_Why does Day Care / Nursery data appear even if there are no Pokémon in them?_**

When you pick up a Pokémon from the Day Care, the game marks the slot as unused, but doesn't clear the previous Pokémon's data. However, it actually provides an safety check if you start the Breeding bot with one or no Pokémon in the Day Care. Instead of producing the egg with an empty Pokémon slot, it uses the data of the previous Pokémon to produce a "valid egg".

***

**_In Generation 7 games, why does the TID field not match with the ID shown in the Trainer Passport?_**

The ID value shown in your Trainer Passport is generated from your TID and SID. In fact, the TID/SID mechanics from older generations are still the same in the new games (including the ESV/TSV system), they are just displayed differently in-game. Their usage in this application is the same as PKHeX, using two fields to change it, the value that will be shown in-game is displayed in a tooltip if you hover over the trainer's or the Pokémon's TID/SID fields.

***

**_How do I use a bot? Which bots are available?_**

See [this page](https://github.com/drgoku282/PKMN-NTR/wiki/Bots) of the wiki for general instructions. If you're looking or specific instructions for each bot see:

- Breeding bot
  - [Generation 6](https://github.com/drgoku282/PKMN-NTR/wiki/Breeding-bot-(Gen-6))
  - [Generation 7](https://github.com/drgoku282/PKMN-NTR/wiki/Breeding-bot-(Gen-7))
- Wonder Trade bot
  - [Generation 6](https://github.com/drgoku282/PKMN-NTR/wiki/Wonder-Trade-bot-(Gen-6))
  - [Generation 7](https://github.com/drgoku282/PKMN-NTR/wiki/Wonder-Trade-bot-(Gen-7))
- Soft-reset bot
  - [Generation 6](https://github.com/drgoku282/PKMN-NTR/wiki/Soft-reset-bot-(Gen-6))
  - [Generation 7](https://github.com/drgoku282/PKMN-NTR/wiki/Soft-reset-bot-(Gen-7))

If you need instructions for building a filter to use with the Breeding and Soft-reset bots see [this page](https://github.com/drgoku282/PKMN-NTR/wiki/Filters). Also, you can create your own Mini-bots by using the [Script Builder](https://github.com/drgoku282/PKMN-NTR/wiki/Script-Builder).

***

**_Why did the bot stop working suddenly?_**

Although there are lots of check to make the bot running as consistently as possible, the bot it's not perfect and can hang at any time, mostly due Wi-Fi communication lag. Your best bet is stop the bot and/or restarting the application and try again. If the error repeats frequently in the same situation, you should report it on GBATemp or by opening an issue in this site. Remember to keep the log if you're asked for it.

***

**_After I stopped a bot, the 3DS' buttons and/or touchscreen doesn't respond, but the game seems to be running fine, how can I fix this?_**

Do not worry, just open the _Remote Controls_ tool and send some commands to fix it.

***

**_How can I make the bot stop ASAP? Sometimes the Stop Bot button takes several seconds to stop._**

Close the application (will ask for confirmation), press the _Disconnect_ button and/or press the Home Button on your 3DS. The program might crash afterwards but it's harmless.

***

**_While using the Soft-reset bot, after a soft-reset the 3DS gets stuck on a black screen, can it be fixed?_**

No, it seems to be an error on NTR. The black screen can happen at any time, even after a couple of soft-restes and sometimes it might take over 9000 resets. Sadly it is impossible to predict and it might never be fixed, but using newer versions of the program and NTR might help.

***

**_How can I use the program to work with illegal pokémon?_**

Start the program from a command window with the "-hax" argument. Remember, you can be banned at any time for using illegal pokémon, and the ban can be permanent.

***

**_I think you can implement an awesome new feature to the program, how can I contact you aobut this?_**

Feel free to ask in [GBATemp](https://gbatemp.net/threads/pkmn-ntr-real-time-memory-editing-program-for-pok%C3%A9mon-games-wip.448588/) or by opening an issue in this site. However certain functions will not be implemented because they are impractical for the program (see next question).

***

**_Which features will not be implemented?_**

- Support for games from older generations. Virtual Console games support is possible, but will not be implemented by me. DS games support is impossible.
- Support for ROM Hacks.
- Anything that involves fishing.
- Pokédex manipulation.
- Dumping opponent team during a battle.
- Horde bot in Generation 6.

Anything on this list is subject to change.

***

**_I want to compile the program myself but I get a lot of errors/missing namespaces/solution doesn't open..._**

PKMN-NTR has PKHeX as dependency, you need to have both source files in order to compile the application. See the [Compilation](https://github.com/drgoku282/PKMN-NTR/wiki/Compilation) page for more details.

***

**_I found a bug in the program, how can I report it?_**

The best way to keep on touch about bugs, suggestions, etc. is by opening an [issue](https://github.com/drgoku282/PKMN-NTR/issues) in this site. You can also post a message in [GBATemp](https://gbatemp.net/threads/pkmn-ntr-real-time-memory-editing-program-for-pok%C3%A9mon-games-wip.448588/). Remeber to keep the log if you're asked for it.
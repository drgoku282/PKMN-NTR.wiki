The [Soft-reset](https://github.com/drgoku282/PKMN-NTR/wiki/Soft-reset-bot) and the [Breeding](https://github.com/drgoku282/PKMN-NTR/wiki/Breeding-bot) bot have feature that allows you to stop the bots when the pokémon or egg you encounter have certain stats or characteristics. These sets of data are called filters.

# Usage
Before starting to use the Soft-reset bot or the Filter mode of the Breeding bot, you should create and add filters to the list to determine which conditions will stop the bot. All these filters works in **OR** logic, the results of one filter will not affect other filters, the bot will stop when the pokémon matches any of the filters of the list.

The first step is creating a filter, in the tabs you can pick Shininess, Nature, Ability, Type of Hidden Power, Gender and minimum set of IV's. If you don't care about a certain characteristic, you can leave it blank.

When you've entered the desired information you must press the Add button to add the filter to the list. If you want to remove a filter, click the first cell (left to the Shiny column) in the row you want to remove and press the Remove button.

If you want to keep your current filters and use them later, you can press the Save button. The filters will be saved in an .csv file called "SoftResetFilters" or "BreedingFilters", depending on the bot, these files will be created in a folder called "Bot" located in the same folder as the main application. You can retrieve it later with the Load button.

# Notes
- Always leave the gender field blank when the pokémon is genderless.
- The IVs represent the minimum desired value for that IV, for example if you set it to 0, all values will pass, if you set it to 30, only pokémon with an IV of 30 or 31 will pass.
- Be careful when using the Hidden Power and the IV feature at the same time, for example, don't ask for all stats having a IV of 31 and a Hidden Power other than Dark. Other example: Ask for Hidden Power Fighting when the Pokémon has three IV's set to 31. As these conditions are impossible to met, the bot will soft reset endlessly until you stop it.
- Also make sure the Gender / Ability / etc. is possible to obtain.
- You can use the Perfect IV field to set a minimum amount of IVs that must have a value of 31.
- When using filters with the soft-reset bot, be careful with your requests, most event pokémon has its Shininess defined in the Wonder Card, this also applies sometimes for all other fields, check the event information before starting.

# Example

Let's suppose you are breeding for Ralts eggs and you want to stop when one of those events occur:

- You get a Male Ralts with Jolly nature and 31 IV's in Attack and Speed.
- You get any Ralts with a Bold nature and the Synchronize ability.
- You get any egg that would hatch on a shiny Ralts.

Follow these steps:

1. In the Breeding tab, select "Filter" in the Mode field.
2. Enter Jolly in the Nature field, Male in the Gender field, 31 in the ATK field and 31 in the SPE field. Leave all other fields blank or in zero, respectively. Click on the Add button.
3. Enter Bold in the Nature field, Synchronize in the Ability field. Leave all other fields blank and the IV fields set to zero. Click on the Add button.
4. Leave all fields blank and all IV fields set to zero. Check the Shiny box. Click on the Add button.
5. Save your filters and start the bot.
6. Wait until the bot finds your pokémon.

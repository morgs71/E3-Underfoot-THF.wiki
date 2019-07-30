These ini files are located in the **e3 Macro Inis** folder.  The only one of these that must be changed at start up is the General Settings.ini.  The rest are used to fine tune E3 as you continue on your journey.  All these files will be explained below, and examples of my personal files are provided.


***
**Advanced Settings.ini**

This file is used to setup the functions of the different class.  It also lets you turn on debug settings for certain aspects of E3.  Each class will have parts of E3 ranked by importance that the bots will check and execute.  It is recommended that the novice user not touch this file.


***


**e3 Data.ini**

This file keeps variable data on certain aspects of game play such as pet weapons and file paths.  This file does not need to be changed it is filled in automatically.

***
**Enrage Settings.ini**

This file controls which mobs the auto attack off function for enrage works on.  This list if filled out automatically as you encounter mobs, and generally does not need to be changed unless you want enrage to not trigger attack off on certain mobs.


***
**General Settings.ini**

This is an important file which does need to be changed before you start playing.  It contains settings for how E3 will operate, and some fields are blank at start up. Go through this and fill in the fields after you make your characters, but before playing.  If any confusion exists its best to check the example ini included.

***
**Item Timers.ini**

This ini lets you set item cool down timers for certain items that E3 can not auto detect in game.  When E3 senses this on an item it will automatically add it to this ini, and let you know in game.  You then have to manually enter the correct cool down timer into the ini and save it.

***
**Loot Settings.ini**

This ini controls the auto loot and sell functions.  As your bots loot an item with auto loot E3 will add an entry to this file.  You can then change each entry to Skip , Destroy, or Keep|# an item.  If you add /sell to the end of a line the auto sell feature will sell this item when you go to a merchant.  If interested you can replace this file with my example file which has had extensive work done to it, but beware most lower level quest pieces are destroyed.

***
**Saved Groups.ini**

This ini keeps track of any groups you have saved.  This can be edited as needed to change group make up, or you can do in game with commands.


***
**Spell Aliases.ini**

This ini handles aliases or nicknames for spells in game.  For example /tell bot SoW with have the bot cat Spirit of Wolf on you if it has the spell.  Here you can set custom aliases for any spell.


***
**Tribute Settings.ini**

This ini is for turning on and off tribute in zones.  This function is untested as I do not believe it works correctly on THF.  It is recommended to leave it alone.
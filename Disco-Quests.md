Quests would provide a way to create simple events that can be chained to produce quests (or missions if you like).

A simple example (I'm sure others could come up with far more interesting things):

1. An NPC in Planet Erie has one of it's infocards replaced with a clue that says:

"I heard that there is a fighter wreck somewhere in the Ralston Ice Field, and that the pilot was carrying sensitive information that was never recovered."

2. The player flies off to Ralston Ice Field and eventually finds the Gaeta. When they shoot at it, it drops the usual stuff, but also another item that contains more information:

"Log entry: I am proceeding to Bethlehem Station to find a man named John Doe, who I am told may be able to point me in the direction of the last known whereabouts of a Liberty Rogue who was attempting to smuggle a prototype weapon to the New York system."

3. Player flies to Bethlehem Station and goes to the bar looking for John Doe. After a couple of tries they talk to Doe and get another clue from his infocard:

"The Rogue was very cautious and didn't want to take the trade lane to the New York system. Last I heard he set off towards the Wilkes-Barre Asteroid Field in search of a jump hole, but was never heard from again and the weapon was never recovered."

4. Player flies off towards the asteroid field, eventually finds the Ogre wreck, and is rewarded with a prototype gun after shooting it.


Seems to me like there are tons of possibilities for a system like this - it could be a new way of leveraging a lot of of the existing content and systems in Disco, and it does not seem difficult to implement.

Possible uses:

* Treasure hunt style quests (these could be devised by anyone, or even by multiple people contributing different stages)
* Story-line quests (could be used by individuals/factions/devs to provide more immersion)
* Enhance exploration - people could discover and embark on various quests around Sirius, giving them more of a purpose to explore

Basically it just needs a simple interface for mixing/matching clue/reward stages to create these quests, and then a way to track progress so that the clue/reward from the next stage stage can only be accessed once the player has completed the previous stage.

My simple PoC supports two methods of providing clues/rewards:

1. Modified rumor infocard for bar NPCs to provide a clue
2. Loot dropped from a wreck that has it's infocard modified to provide a clue (or provide a reward if it's the last stage of the quest)
3. General object infocard modification for a pop up dialog that can be used in some cases (like /showinfo)

The technical possibilities for adding to this seem endless. Lots of interesting possibilities come to mind like spawning a temporary base or jump hole somewhere as a prop, spawning NPCs that drop something useful when destroyed, and perhaps some special effects that are rarely otherwise used could be leveraged in some cases. I'm sure you can think of more possibilities than I can given your experience.
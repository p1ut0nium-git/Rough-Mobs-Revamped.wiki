# FAQ

* Can you add a feature?

   I might. Feel free to make a request on the [Issue Tracker](https://github.com/p1ut0nium-git/Rough-Mobs-Revamped/issues).

* Can you fix this bug?

   Please report all issues on the [Issue Tracker](https://github.com/p1ut0nium-git/Rough-Mobs-Revamped/issues).

* What version of Forge is this compiled against?

   1.12.2 - Forge version 14.23.5.2768
   
   1.16.5 - Forge version 36.2.20

* Is this server side, or client side?

   For 1.12.2, It is required on both client and server currently. I am looking into a way to either disable client code/features or create a client-side plugin to add client features so that server owners can have the base mod installed without clients needing it unless the server config requires it.

   For 1.16.5, it is currently server only.

Can I add localized language files?
Grab the en_us.lang file from here: https://github.com/p1ut0nium-git/Rough-Mobs-Revamped/blob/1.12.2/src/main/resources/assets/roughmobsrevamped/lang/en_us.lang
Copy it into your language file and modify the translation. Put it in a resource pack or send it to me on GitHub and I will patch it into the mod.

Are Rough Mobs custom mobs?
No. Rough Mobs are simply Vanilla mobs with special abilities and (in some cases) equipment added. The only exceptions are the Champion/Boss mobs which are custom entities.

Does RMR control spawn rates?
Not currently. Use something like InControl for that.

How do I use Game Stages?
Required: Game Stages mod. You can enable each stage you want to use in the config, or simply enable the GameStages_All option to enable all of them at the same time. Now, you must give the player the enabled stages at runtime(via quests, achievements, etc.) in order for Rough Mobs with those features to spawn near them. The names of each stage to be used in game are found in the config file's gamestages comment section. Adding a game stage can be tested with: /gamestage add @p roughmobsequip A custom data pack or the CraftTweaker mod are great ways to implement a Game Stages system for RMR.

Do I keep the old Rough Mobs 2 mod? 
No. You can't use them both together. Delete that mod, and use this one instead. It has all the same functionality, and will conflict with the old version.

How do I add mod entities to have custom Attributes?
Currently, only entities that are classified as Monsters can be added. No passive mobs. For monsters, you can add them using the mod entity’s resource location (modid:entity). For example: tektopia:guard;generic.maxHealth;1;4

How is the ‘weight’ calculated for equipment
it works alot like adding names to a hat, then drawing from the hat. Each item in the list is added to the potential item pool X (weight) times. So a diamond sword with a weight of 3 is added to the pool 3 times, while an iron sword with a weight of 6 is added to the pool 6 times, making the total pool size 9. Then a random test is done based on the pool size. The greater an item’s weight, the more chances it has to be picked. The iron sword thus has a 6 in 9 chance of being given to the mob, assuming the give item chance test passed.

How do I add modded items to the config?
By using: modid:itemname;weight;(optional dimension id) - Here's an example 1.12.2 config for More Swords Legacy in the main hand, and Spartan Shields in the off hand:

    # These equipped in any dimension (dim specifier left blank)
    S:zombieEquipmentMainhand <
        msmlegacy:draconic_blade;3
        msmlegacy:vampiric_blade;2
        msmlegacy:relic_molten;1
        msmlegacy:wither_bane;2
    >

    # These only equipped in the Nether (dim -1)
        S:zombieEquipmentOffhand <
        spartanshields:shield_basic_stone;3;-1
        spartanshields:shield_basic_gold;1;-1
        spartanshields:shield_basic_iron;2;-1
        spartanshields:shield_basic_constantan;1;-1
    >
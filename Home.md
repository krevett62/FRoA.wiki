Welcome to the FRoA wiki!

What's this?
Well let's say it's a "Framework" for an old-school type dungeon crawler. I love the old style and difficulty (wizardry like), unforgiving combat, etc...

For now I say only "Framework" as the engine is slowly building. I'm not really proficient in coding (excepted in vba) and it all started with old excel sheets and userforms all managing rather complex rules. Then AI came, and I also discovered Godot wich is free and then why not?
I love the "mechanics" side of any RPG, always searching how everything work so building some kind of engine where I could tweak the rules became this project. Only made during my free time (shared with many other hobbies ;) ) so don't expect "game".

Most of the code is done by AI with my prompts and I try to test when time permits. For now the engine allows the following things (with probably many bugs to find): note that every limit here is (excepted number of characters in a single team) is tweakable through a constants file.
-starting in a "hub" like a wizardry game (tavern, inn, merchant, temple, training grounds)
-building teams of up to 6 characters, having multiple teams (up to 4) and characters up to 20
-rules use a mix of recent and older D20 systems (increasing AC, and there's also in the code a combat_debug arena that can swith to d100 rules j-rpg style remnant of the excel sheet)
-combat is turn by turn, initiative based (each turn)
-navigating on a worldmap, navigating between multiple maps (regions), each containing sites (towns, dungeons and POI)
-travel events, dungeon navigation in blobber first-person view and coded in ASCII
-skill & multiple spell systems (using slots, mp, daily or ncounter number of uses, recharge style from monsters, almost everything you can think of but not tested for all!)
-classes for items, properties system, class, race, powers and effects, status, feats, regions, sites, events, dungeons, encounters, treasure (probably missing a few here) -> these mainly need adding some data to build something
-combat including enemy range (close, medium, long) and team positioning (front liners are attacked much more often than the rest of the team), surprise attacks
-10 slot save system (with hardcore mode or manual mode)
-working statsheet for the different systems d20/d100 (only d20 is used ingame, d100 in debug_arena for fun)
-debug screen in game to edit change things on the fly
-options to tweak difficulty (default is wizardry like, tweakable options are saving mode, level 1 hp (max/roll), level up hp (max/roll), never fail scroll writing, never lose failed scrolls, lucky sign (default to on can be a bonus as well as an hindrance to a character)

-> everything cited there is coded through classes in the code each having its separate file (ficheEntite, ficheCapacite, ficheEffet, ficheRegion, ficheSite, etc... I'm missing quite a lot here!) but there's data to create using these classes (resources in godot) to really build a game (for now only a few sample resources are really working others need editing)

Sorry but all comments in the code are in french (I usually make them in english but as IA has seen I was french it turned all my variable names and comment with french terms I should have told it at the beginning!)

For now I'd say this is a 0.1 engine framework ;) thanks for visiting

Below I share some screenshot of what can be done with the engine for now

<img width="1657" height="932" alt="image" src="https://github.com/user-attachments/assets/5495a2b5-2f13-4355-93c1-aec36e8e20f6" />

<img width="1893" height="1049" alt="image" src="https://github.com/user-attachments/assets/28af6dac-3303-4c4f-aa0e-92190621c3fd" />

<img width="1695" height="856" alt="image" src="https://github.com/user-attachments/assets/0f3825cb-6e7d-46ae-abf5-15f80bdcf76d" />

<img width="1716" height="1026" alt="image" src="https://github.com/user-attachments/assets/6a35544d-9801-4d72-8896-c2f59e9c94a6" />




<img width="1914" height="1012" alt="image" src="https://github.com/user-attachments/assets/236887da-d0a9-4a72-b14f-8604b338f2d4" />





### Flag Map

All flags are stored from the address 0xF686 (=0xFFF686) to 0xF705 (=0xFFF705) in RAM. Each byte in memory is considered 8 bits.
Each flag requires 1 bit of memory. All flags are therefore stored from most significant (=first) bit to less significant (=eighth) bit in each byte. The index of any flag is at the same time the bit address of this flag counted up from the first bit at the byte address 0xFFF686. A flag is set, if the corresponding bit value is 1.
Example: As soon as you choose the difficulty HARD at the game start, the flag "difficulty 1" with the number 78 (in decimal) is set. 78 divided by 8 gives 9 remainder 6. To get the RAM address of this flag add 9 bytes (in hex) to 0xFFF686 (receive 0xFFF68F) and then add 6 bits (in hex) (receive 0xFFF68F-6). If the byte at 0xFFF68F was 00000000 before, setting the flag will change this byte to 00000010. As the binary number 00000010 is 02 in hex, setting the difficulty 1 flag means to add the hex byte value 02 to the previous hex byte value stored at the RAM address 0xFFF68F.

|Address in RAM        |Flag index in hex|Flag index in decimal|Description|
|:---------------------|:--------|:------------|:----------|
||||**Summary**|
|0xF686-0..0xF689-7 |000..01F|0000..0031|Character has joined the force
|0xF68A-0..0xF68D-7 |020..03F|0032..0063|Character is in active party
|0xF68E-0..0xF68E-1 |040..041|0064..0065|Vehicle is available
|0xF68E-2..0xF68F-5 |042..04D|0066..0077|Follower setups
|0xF68F-6..0xF690-1 |04E..051|0078..0081|Main game setups (1 flag unused)
|0xF690-2..0xF690-7 |052..057|0082..0087|Follower setups (3 flags unused)
|0xF691-0..0xF695-7 |058..07F|0088..0127|Battle mechanics (21 flags unused)
|0xF696-0..0xF6A1-5 |080..0DD|0128..0221|Chest, barrel or vase has been emptied (2 flags unused)
|0xF6A1-6..0xF6A5-7 |0DE..0FF|0222..0255|unused flags (= 34 potential flags for chests, barrels or vases)
|0xF6A6-0..0xF6A9-0 |100..118|0256..0280|Map setup temp flags (used to skip dialogue lines; cleared when entering a new map; 14 unused flags)
|0xF6A9-1..0xF6B5-7 |119..17F|0281..0383|unused flags (= 103 potential temp flags for Map setups)
|0xF6B6-0..0xF6B6-1 |180..181|0384..0385|Jewel has been obtained
|0xF6B6-2..0xF6B7-7 |182..18F|0386..0399|In battle cutscene has played (region activated; 10 unused flags)
|0xF6B8-0..0xF6BE-1 |190..1C1|0400..0449|Battle has been unlocked (cleared after completing the battle; 5 flags unused)
|0xF6BE-2..0xF6C4-3 |1C2..1F3|0450..0499|Intro cutscene of battle has played (5 flags unused)
|0xF6C4-4..0xF6CA-5 |1F4..225|0500..0549|Battle has been completed (= start of after battle cutscene; 5 flags unused)
|0xF6CA-6..0xF6D0-7 |226..257|0550..0599|unused flags (=50 potential battle flags)
|0xF6D1-0..0xF702-7 |258..3E7|0600..0999|Story events have taken place
|0xF703-0..0xF705-7 |3E8..3FF|1000..1023|unused flags
|.|.|.|. 
||||**Single flags**|
|0xF690-0	    |||set when a new game has begun
|0xF690-1	    |||
|0xF690-2	    |||
|0xF690-3	    |||
|0xF690-4           |
|0xF690-5           |
|0xF690-6           |
|0xF690-7           |
|0xF691-0	    |||set when game is saved from a battle
|0xF691-1	    |||set after Yes/No decision in story (e.g. set after Bowie said Yes to bringing up the plank on the crashed ship)
|0xF691-2	    |||battle region trigger 0
|0xF691-3	    |||battle region trigger 1
|0xF691-4	    |||battle region trigger 2
|0xF691-5	    |||battle region trigger 3
|0xF691-6	    |||battle region trigger 4
|0xF691-7	    |||battle region trigger 5
|0xF692-0	    |||battle region trigger 6
|0xF692-1	    |||battle region trigger 7
|0xF692-2	    |||battle region trigger 8
|0xF692-3	    |||battle region trigger 9
|0xF692-4	    |||battle region trigger 10
|0xF692-5	    |||battle region trigger 11
|0xF692-6	    |||battle region trigger 12
|0xF692-7	    |||battle region trigger 13
|0xF693-0           |
|0xF693-1           |
|0xF693-2           |
|0xF693-3           |
|0xF693-4           |
|0xF693-5           |
|0xF693-6           |
|0xF693-7           |
|0xF694-0           |
|0xF694-1           |
|0xF694-2           |
|0xF694-3           |
|0xF694-4           |
|0xF694-5           |
|0xF694-6           |
|0xF694-7           |
|0xF695-0           |
|0xF694-1           |
|0xF694-2           |
|0xF694-3           |
|0xF694-4           |
|0xF694-5           |
|0xF694-6           |
|0xF694-7           |
|0xF695-0           |
|0xF695-1           |
|0xF695-2           |
|0xF695-3           |
|0xF695-4           |
|0xF695-5           |
|0xF695-6           |
|0xF695-7           |
|0xF696-0..0xF6A5-7 |080..0FF|0128..0255|Item found (in a chest, barrel or a vase) Details below : 
|0xF696-0	    |||Medical Herb (Granseal school basement, vase)
|0xF696-1	    |||Medical Herb (Granseal castle weapons storage, chest)
|0xF696-2	    |||Angel Wing (Granseal school weapons storage, chest)
|0xF696-3	    |||Antidote (Granseal castle weapons storage, chest)
|0xF696-4           |
|0xF696-5           |
|0xF696-6           |
|0xF696-7           |
|0xF697-0           |
|0xF697-1           |
|0xF697-2           |
|0xF697-3           |
|0xF697-4           |
|0xF697-5           |
|0xF697-6           |
|0xF697-7           |
|0xF698-0           |
|0xF698-1           |
|0xF698-2           |
|0xF698-3           |
|0xF698-4           |
|0xF698-5           |
|0xF698-6           |
|0xF698-7           |
|0xF699-0           |
|0xF699-1           |
|0xF699-2           |
|0xF699-3           |
|0xF699-4           |
|0xF699-5           |
|0xF699-6           |
|0xF699-7           |
|0xF69A-0           |
|0xF69A-1           |
|0xF69A-2           |
|0xF69A-3           |
|0xF69A-4           |
|0xF69A-5           |
|0xF69A-6           |
|0xF69A-7           |
|0xF69B-0           |
|0xF69B-1           |
|0xF69B-2           |
|0xF69B-3           |
|0xF69B-4           |
|0xF69B-5           |
|0xF69B-6           |
|0xF69B-7           |
|0xF69C-0           |
|0xF69C-1           |
|0xF69C-2           |
|0xF69C-3           |
|0xF69C-4           |
|0xF69C-5           |
|0xF69C-6           |
|0xF69C-7           |
|0xF69D-0           |
|0xF69D-1           |
|0xF69D-2           |
|0xF69D-3           |
|0xF69D-4           |
|0xF69D-5           |
|0xF69D-6           |
|0xF69D-7           |
|0xF69E-0           |
|0xF69E-1           |
|0xF69E-2           |
|0xF69E-3           |
|0xF69E-4           |
|0xF69E-5           |
|0xF69E-6           |
|0xF69E-7           |
|0xF69F-0           |
|0xF69F-1           |
|0xF69F-2           |
|0xF69F-3           |
|0xF69F-4           |
|0xF69F-5           |
|0xF69F-6           |
|0xF69F-7           |
|0xF6A0-0           |
|0xF6A0-1           |
|0xF6A0-2           |
|0xF6A0-3           |
|0xF6A0-4           |
|0xF6A0-5           |
|0xF6A0-6           |
|0xF6A0-7           |
|0xF6B7-7	    |||Set after first save, or at first battle's start cutscene
|0xF6B8-1	    |||Set when guard opens the way to Tower for the first time / Cleared when battle 1 completed
|0xF6B8-2	    |||Set when JAHA joins the Force / Cleared when Battle 2 completed
|0xF6B8-3	    |||Set when battle 3 engaged
|0xF6BE-3	    |||Set at the beginning of Battle 1
|0xF6BE-4	    |||Set at the beginning of Battle 2
|0xF6BE-5	    |||Set at the beginning of Battle 3
|0xF6C0-6           |||Set at the beginning of Battle 20
|0xF6C4-4           |||Battle 0 completed
|0xF6C4-5	    |||Battle 1 completed
|0xF6C4-6	    |||Battle 2 completed
|0xF6C4-7	    |||Battle 3 completed
|0xF6C5-0	    |||Battle 4 completed
|0xF6C6-0	    |||Battle 12 completed
|0xF6C7-0	    |||Battle 20 completed
|0xF6C8-0	    |||Battle 28 completed
|0xF6C9-0	    |||Battle 36 completed
|0xF6CA-0	    |||Battle 44 completed
|0xF6D2-0..0x????-? |||Story related flags. Details below :
|0xF6D2-0	    |||Agreed to go to Castle
|0xF6D1-1	    |||Bowie has been intercepted by his mother
|0xF6D1-2	    |||Bowie has talked to Astral in the school basement
|0xF6D1-3	    |||Disagreed to go to Castle
|0xF6D1-4	    |||Access to the castle is now authorized by the guards
|0xF6D1-5	    |||Astral has leaved the King's room
|0xF6D1-6           |
|0xF6D1-7	    |||Disagreed to go to Tower
|0xF6D2-0	    |||Agreed to go to Tower
|0xF6D2-1	    |||Astral has exorcised the King
|0xF6D2-2	    |||The King has ordered the Force to go see Hawel
|0xF6D2-3           |
|0xF6D2-4           |
|0xF6D2-5           |
|0xF6D2-6           |
|0xF6D2-7           |
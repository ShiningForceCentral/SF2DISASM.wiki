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
|0xF6A9-1..0xF6B5-7 |119..17F|0281..0383|unused flags (= 103 potential temp flags for map setups)
|0xF6B6-0..0xF6B6-1 |180..181|0384..0385|Jewel has been obtained
|0xF6B6-2..0xF6B7-7 |182..18F|0386..0399|In battle cutscene has played (region activated; 10 unused flags)
|0xF6B8-0..0xF6BE-1 |190..1C1|0400..0449|Battle has been unlocked (cleared after completing the battle; 5 flags unused)
|0xF6BE-2..0xF6C4-3 |1C2..1F3|0450..0499|Intro cutscene of battle has played (5 flags unused)
|0xF6C4-4..0xF6CA-5 |1F4..225|0500..0549|Battle has been completed (= start of after battle cutscene; 5 flags unused)
|0xF6CA-6..0xF6D0-7 |226..257|0550..0599|unused flags (= 50 potential battle flags)
|0xF6D1-0..0xF702-7 |258..3E7|0600..0999|Story events have taken place
|0xF703-0..0xF705-7 |3E8..3FF|1000..1023|unused flags
|.|.|.|. 
||||**Single flags**|
|0xF686-0|0000|0000|Bowie has joined the force
|0xF686-1|0001|0001|Sarah has joined the force
|0xF686-2|0002|0002|Chester has joined the force
|0xF686-3|0003|0003|Jaha has joined the force
|0xF686-4|0004|0004|Kazin has joined the force
|0xF686-5|0005|0005|Slade has joined the force
|0xF686-6|0006|0006|Kiwi has joined the force
|0xF686-7|0007|0007|Peter has joined the force
|0xF687-0|0008|0008|May has joined the force
|0xF687-1|0009|0009|Gerhalt has joined the force
|0xF687-2|000A|0010|Luke has joined the force
|0xF687-3|000B|0011|Rohde has joined the force
|0xF687-4|000C|0012|Rick has joined the force
|0xF687-5|000D|0013|Elric has joined the force
|0xF687-6|000E|0014|Eric has joined the force
|0xF687-7|000F|0015|Karna has joined the force
|0xF688-0|0010|0016|Randolf has joined the force
|0xF688-1|0011|0017|Tyrin has joined the force
|0xF688-2|0012|0018|Janet has joined the force
|0xF688-3|0013|0019|Higins has joined the force
|0xF688-4|0014|0020|Skreech has joined the force
|0xF688-5|0015|0021|Taya has joined the force
|0xF688-6|0016|0022|Frayja has joined the force (also Creed's mansion has been damaged from the inside by Oddler)
|0xF688-7|0017|0023|Jaro has joined the force
|0xF689-0|0018|0024|Gyan has joined the force
|0xF689-1|0019|0025|Sheela has joined the force
|0xF689-2|001A|0026|Zynk has joined the force
|0xF689-3|001B|0027|Chaz has joined the force
|0xF689-4|001C|0028|Lemon has joined the force
|0xF689-5|001D|0029|Claude has joined the force
|0xF689-6|001E|0030|Character 31 has joined the force
|0xF689-7|001F|0031|Character 32 has joined the force
|.|.|.|.
|0xF68A-0|0020|0032|Bowie is in active party
|0xF68A-1|0021|0033|Sarah is in active party
|0xF68A-2|0022|0034|Chester is in active party
|0xF68A-3|0023|0035|Jaha is in active party
|0xF68A-4|0024|0036|Kazin is in active party
|0xF68A-5|0025|0037|Slade is in active party
|0xF68A-6|0026|0038|Kiwi is in active party
|0xF68A-7|0027|0039|Peter is in active party
|0xF68B-0|0028|0040|May is in active party
|0xF68B-1|0029|0041|Gerhalt is in active party
|0xF68B-2|002A|0042|Luke is in active party
|0xF68B-3|002B|0043|Rohde is in active party
|0xF68B-4|002C|0044|Rick is in active party
|0xF68B-5|002D|0045|Elric is in active party
|0xF68B-6|002E|0046|Eric is in active party
|0xF68B-7|002F|0047|Karna is in active party
|0xF68C-0|0030|0048|Randolf is in active party
|0xF68C-1|0031|0049|Tyrin is in active party
|0xF68C-2|0032|0050|Janet is in active party
|0xF68C-3|0033|0051|Higins is in active party
|0xF68C-4|0034|0052|Skreech is in active party
|0xF68C-5|0035|0053|Taya is in active party
|0xF68C-6|0036|0054|Frayja is in active party
|0xF68C-7|0037|0055|Jaro is in active party
|0xF68D-0|0038|0056|Gyan is in active party
|0xF68D-1|0039|0057|Sheela is in active party
|0xF68D-2|003A|0058|Zynk is in active party
|0xF68D-3|003B|0059|Chaz is in active party
|0xF68D-4|003C|0060|Lemon is in active party
|0xF68D-5|003D|0061|Claude is in active party
|0xF68D-6|003E|0062|Character 31 is in active party
|0xF68D-7|003F|0063|Character 32 is in active party
|.|.|.|.
|0xF68E-0|0040|0064|Raft is available
|0xF68E-1|0041|0065|Caravan is available
|.|.|.|.
|0xF68E-2|0042|0066|Sarah + Chester are followers
|0xF68E-3|0043|0067|Peter is a follower
|0xF68E-4|0044|0068|Oddler is a follower
|0xF68E-5|0045|0069|Fairy is a follower
|0xF68E-6|0046|0070|Sir Astral is a follower
|0xF68E-7|0047|0071|Lemon is a follower
|0xF68F-0|0048|0072|Kazin is a follower
|0xF68F-1|0049|0073|Slade is a follower
|0xF68F-2|004A|0074|Sir Astral + King Granseal + Minister are followers
|0xF68F-3|004B|0075|Luke is a follower
|0xF68F-4|004C|0076|Zynk is a follower
|0xF68F-5|004D|0077|Old man is a follower
|.|.|.|.
|0xF68F-6|004E|0078|Difficulty 1 has been set on witch screen (used for Hard and Ouch)
|0xF68F-7|004F|0079|Difficulty 2 has been set on witch screen (used for Super and Ouch)
|0xF690-0|0050|0080|A new map has been loaded (e.g. when a new game has begun; cleared after ordering a weapon at the Dwarven Blacksmith in order to force Bowie to leave the Dwarf Village after ordering a new weapon)
|0xF690-1|0051|0081|unused flag
|.|.|.|.
|0xF690-2|0052|0082|Frayja is a follower
|0xF690-3|0053|0083|King + Minister are followers
|0xF690-4|0054|0084|Rohde is a follower
|0xF690-5|0055|0085|unused flag
|0xF690-6|0056|0086|unused flag
|0xF690-7|0057|0087|unused flag
|.|.|.|.
|0xF691-0|0058|0088|The game has been suspended and saved from a battle
|0xF691-1|0059|0089|Holds player's last Yes(=1)/No(=0) decision in story to go into battle
|0xF691-2|005A|0090|battle region trigger 0
|0xF691-3|005B|0091|battle region trigger 1
|0xF691-4|005C|0092|battle region trigger 2
|0xF691-5|005D|0093|battle region trigger 3
|0xF691-6|005E|0094|battle region trigger 4
|0xF691-7|005F|0095|battle region trigger 5
|0xF692-0|0060|0096|battle region trigger 6
|0xF692-1|0061|0097|battle region trigger 7
|0xF692-2|0062|0098|battle region trigger 8
|0xF692-3|0063|0099|battle region trigger 9
|0xF692-4|0064|0100|battle region trigger 10
|0xF692-5|0065|0101|battle region trigger 11
|0xF692-6|0066|0102|battle region trigger 12
|0xF692-7|0067|0103|battle region trigger 13
|0xF693-0|0068|0104|battle region trigger 14
|0xF693-1|0069|0105|battle region trigger 15
|0xF693-2|006A|0106|unused flag
|0xF693-3|006B|0107|unused flag
|0xF693-4|006C|0108|unused flag
|0xF693-5|006D|0109|unused flag
|0xF693-6|006E|0110|unused flag
|0xF693-7|006F|0111|unused flag
|0xF694-0|0070|0112|Bowie has attacked and beaten Taros with the Achilles Sword (This flag will not be set when using the instant victory cheat!)
|0xF694-1|0071|0113|unused flag
|0xF694-2|0072|0114|unused flag
|0xF694-3|0073|0115|unused flag
|0xF694-4|0074|0116|unused flag
|0xF694-5|0075|0117|unused flag
|0xF694-6|0076|0118|unused flag
|0xF694-7|0077|0119|unused flag
|0xF695-0|0078|0120|unused flag
|0xF695-1|0079|0121|unused flag
|0xF695-2|007A|0122|unused flag
|0xF695-3|007B|0123|unused flag
|0xF695-4|007C|0124|unused flag
|0xF695-5|007D|0125|unused flag
|0xF695-6|007E|0126|unused flag
|0xF695-7|007F|0127|unused flag
|.|.|.|.
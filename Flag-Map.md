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
|0xF6A6-0..0xF6A9-0 |100..118|0256..0280|Map setup temp flags (used to skip dialogue lines; cleared when entering a new map; 14 flags unused)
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
|0xF690-0|0050|0080|A new map has been loaded (e.g. when a new game has begun; cleared after ordering a weapon at the Dwarven Blacksmith in order to force Bowie to leave the Dwarven Village)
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
|0xF696-0|0080|0128|Vase emptied (Medical Herb, in Granseal school basement, coord=(59|17))
|0xF696-1|0081|0129|Chest emptied (Medical Herb, in Granseal castle, coord=(8|10))
|0xF696-2|0082|0130|Chest emptied (Angel Wing, in Granseal castle, coord=(9|10))
|0xF696-3|0083|0131|Chest emptied (Antidote, in Granseal castle, coord=(10|10))
|0xF696-4|0084|0132|Search point emptied (Mithril, behind Ancient Tower, coord=(15|6))
|0xF696-5|0085|0133|Chest emptied (Power Water, in Ancient Shrine south of Granseal, coord=(19|24))
|0xF696-6|0086|0134|Vase emptied (Healing Seed, in Yeel's first house, coord=(24|26))
|0xF696-7|0087|0135|Chest emptied (Antidote, in Hawel's house, coord=(11|3))
|0xF697-0|0088|0136|Chest emptied (Healing Drop, in Hawel's house, coord=(12|3))
|0xF697-1|0089|0137|Chest emptied (Fairy Powder, in Galam Castle's treasure room, coord=(10|5))
|0xF697-2|008A|0138|Chest emptied (Healing Water, in Galam Castle's treasure room, coord=(11|5))
|0xF697-3|008B|0139|Barrel emptied (Quick Chicken, on Granseal ship's upper deck, coord=(27|6))
|0xF697-4|008C|0140|Barrel emptied (Medical Herb, on Granseal ship's lower deck, coord=(58|9))
|0xF697-5|008D|0141|Barrel emptied (Healing Seed, in New Granseal's unfinished house, coord=(30|25))
|0xF697-6|008E|0142|Barrel emptied (Cheerful Bread, in New Granseal Castle, coord=(2|6))
|0xF697-7|008F|0143|Emblem emptied (Warrior Pride, in New Granseal's headquarters, coord=(43|4))
|0xF698-0|0090|0144|Vase emptied (Bright Honey, in Ribble, coord=(6|22))
|0xF698-1|0091|0145|Sandbox emptied (Mithril, in Ribble, coord=(20|14))
|0xF698-2|0092|0146|Chest emptied (Silver Tank, in the Cave of Darkness, coord=(24|8))
|0xF698-3|0093|0147|Chest emptied (Achilles Sword, in Ribble in Ancient ruins under the tree, coord=(35|6))
|0xF698-4|0094|0148|Barrel emptied (Protect Milk, in Polca in blacksmith's house, coord=(35|6))
|0xF698-5|0095|0149|Vase emptied (Quick Ring, in Bedoe, coord=(20|48))
|0xF698-6|0096|0150|Chest emptied (Steel Sword, in Petro's grandfather's shrine in the far southeast of Parmecia, coord=(9|5))
|0xF698-7|0097|0151|Chest emptied (Power Water, in Ancient Hall south of Ribble, coord=(2|8))
|0xF699-0|0098|0152|Chest emptied (Wooden Panel, in Ancient Hall south of Ribble, coord=(14|2))
|0xF699-1|0099|0153|Barrel emptied (Running Pimento, in Hassan's bar, coord=(23|22))
|0xF699-2|009A|0154|Barrel emptied (Mithril, in Hassan at the port, coord=(15|40))
|0xF699-3|009B|0155|Chest emptied (Healing Water, in Taros' Shrine, coord=(15|7))
|0xF699-4|009C|0156|Fire pit emptied (Dry Stone, in Dwarven Mine, coord=(8|10))
|0xF699-5|009D|0157|Vase emptied (Fairy Powder, in Elven Town's Inn, coord=(24|9))
|0xF699-6|009E|0158|Bookshelf emptied (Secret Book, in Elven Town's Inn, coord=(52|2))
|0xF699-7|009F|0159|Search point emptied (Healing Drop, right side of Harpy Pond, coord=(8|5))
|0xF69A-0|00A0|0160|Chest emptied (Angel Wing, in underground passage to Devil's Tail, coord=(23|15))
|0xF69A-1|00A1|0161|Chest emptied (Brave Apple, in underground passage to Devil's Tail, coord=(24|15))
|0xF69A-2|00A2|0162|Chest emptied (Medical Herb, in underground passage to Devil's Tail, coord=(25|15))
|0xF69A-3|00A3|0163|Chest emptied (Mithril, in underground passage to Devil's Tail, coord=(19|26))
|0xF69A-4|00A4|0164|Chest emptied (Healing Rain, outside moat of Creed's Mansion, coord=(1|23))
|0xF69A-5|00A5|0165|Plant emptied (Antidote, in garden of Creed's Mansion, coord=(5|18))
|0xF69A-6|00A6|0166|Plant emptied (Medical Herb, in garden of Creed's Mansion, coord=(7|19))
|0xF69A-7|00A7|0167|Search point emptied (Running Ring, on the floor near chess desk in Creed's Mansion, coord=(7|12))
|0xF69B-0|00A8|0168|Chest emptied (Fairy Tear, in North Cave, coord=(34|4))
|0xF69B-1|00A9|0169|Mountain tip emptied (Mithril, in North Parmecia between Tristan and Moun, coord=(25|27))
|0xF69B-2|00AA|0170|Barrel emptied (Bright Honey, in Ketto, coord=(4|22))
|0xF69B-3|00AB|0171|Barrel emptied (Healing Water, in Ketto, coord=(29|18))
|0xF69B-4|00AC|0172|Vase emptied (Cheerful Bread, in Pacalon, coord=(33|6))
|0xF69B-5|00AD|0173|Vase emptied (Medical Herb, in Pacalon, coord=(59|17))
|0xF69B-6|00AE|0174|Barrel emptied (Fairy Powder, in Pacalon Castle, coord=(22|4))
|0xF69B-7|00AF|0175|Wall emptied (Pegasus Wing, in Pacalon Castle, coord=(30|19))
|0xF69C-0|00B0|0176|Chest emptied (Mithril, in Pacalon Castle's treasure room, coord=(56|4))
|0xF69C-1|00B1|0177|Chest emptied (Protect Milk, in Caverns of Tristan, coord=(3|4))
|0xF69C-2|00B2|0178|Chest emptied (Healing Seed, in Caverns of Tristan, coord=(39|26))    
|0xF69C-3|00B3|0179|Chest emptied (Shining Ball, outside of Mitula's Shrine, coord=(5|19))
|0xF69C-4|00B4|0180|Chest emptied (Critical Sword, inside of Mitula's Shrine, coord=(3|15))
|0xF69C-5|00B5|0181|Chest emptied (Power Water, inside of Mitula's Shrine, coord=(32|34))
|0xF69C-6|00B6|0182|Chest emptied (Healing Seed, inside of Mitula's Shrine, coord=(34|34))
|0xF69C-7|00B7|0183|Vase emptied (Running Pimento, underground passage of Moun, coord=(10|10))
|0xF69D-0|00B8|0184|Barrel emptied (Angel Wing, underground passage of Moun, coord=(19|6))
|0xF69D-1|00B9|0185|Chest emptied (Nazca Cannon, inside of Nazca Ship, coord=(25|8))
|0xF69D-2|00BA|0186|Tree emptied (Vigor Ball, outside of Sheela's Dojo, coord=(5|19))
|0xF69D-3|00BB|0187|Vase emptied (Brave Apple, Sheela's Dojo, coord=(22|26))
|0xF69D-4|00BC|0188|Mountain emptied (Mithril, east of the Dark Cave, coord=(51|8))
|0xF69D-5|00BD|0189|Chest emptied (Mithril, on outskirts of Sheela's Dojo, coord=(26|42))
|0xF69D-6|00BE|0190|Chest emptied (Blizzard, in Roft, coord=(2|29))
|0xF69D-7|00BF|0191|Chest emptied (Healing Drop, in Roft, coord=(43|6))
|0xF69E-0|00C0|0192|Chest emptied (Valkyrie, on Prism Flower battlefield, coord=(24|27))
|0xF69E-1|00C1|0193|Chest emptied (White Ring, in Dwarven Village, coord=(7|2))
|0xF69E-2|00C2|0194|Chest emptied (Healing Water, in Dwarven Village, coord=(18|18))
|0xF69E-3|00C3|0195|Vase emptied (Demon Rod, underground of Dwarven Village, coord=(44|19))
|0xF69E-4|00C4|0196|Chest emptied (Quick Chicken, underground of Yeel, coord=(15|48))
|0xF69E-5|00C5|0197|Chest emptied (Evil Knuckles, underground of Yeel, coord=(24|60))
|0xF69E-6|00C6|0198|Chest emptied (Evil Axe, in Ancient Shrine south of Granseal, coord=(4|3))
|0xF69E-7|00C7|0199|Devil's Head emptied (Evil Lance, from behind the Statue, coord=(6|5))
|0xF69F-0|00C8|0200|Bush emptied (Evil Shot, near the portcullis in Galam, coord=(43|2))
|0xF69F-1|00C9|0201|Chest emptied (Mithril, on outskirts of Hassan, coord=(1|11))
|0xF69F-2|00CA|0202|Chest emptied (Mithril, on outskirts of Elven Town, coord=(29|27))
|0xF69F-3|00CB|0203|Chest emptied (Healing Seed, in Caverns of Tristan, coord=(20|5))  
|0xF69F-4|00CC|0204|Chest emptied (Mithril, inside Mitula's Shrine, coord=(19|15))
|0xF69F-5|00CD|0205|Table emptied (Chirrup Sandals, in Galam's jail, coord=(56|4))
|0xF69F-6|00CE|0206|Wall emptied (Mithril, in Galam Jail's tunnel, coord=(29|16))
|0xF69F-7|00CF|0207|Chest emptied (Medical Herb, in doubleshop in Galam, coord=(34|23))
|0xF6A0-0|00D0|0208|Chest emptied (Medical Herb, in doubleshop in Galam, coord=(35|23))
|0xF6A0-1|00D1|0209|Barrel emptied (Antidote, in New Granseal in southwest house, coord=(7|15))     
|0xF6A0-2|00D2|0210|Chest emptied (Angel Wing, in New Granseal's item shop, coord=(15|9))
|0xF6A0-3|00D3|0211|Chest emptied (Healing Drop, in New Granseal's weapon shop, coord=(29|2))
|0xF6A0-4|00D4|0212|Chest emptied (Cotton Balloon, on chessboard in Desktop Kingdom, coord=(25|10))
|0xF6A0-5|00D5|0213|Mountain tip emptied (Mithril, in the cave south of Granseal, coord=(30|44))
|0xF6A0-6|00D6|0214|Mountain emptied (Mithril, north of Devil's Tail, coord=(45|9))
|0xF6A0-7|00D7|0215|Chest emptied (Right of Hope, on Fairy Woods battle field, coord=(6|14))
|0xF6A1-0|00D8|0216|Chest emptied (Life Ring, on Fairy Woods battle field, coord=(10|1))
|0xF6A1-1|00D9|0217|Hole emptied (Mithril, near Granseal Castle during earthquake, coord=(35|6))
|0xF6A1-2|00DA|0218|unused flag
|0xF6A1-3|00DB|0219|unused flag
|0xF6A1-4|00DC|0220|Chest emptied (Item nothing, in Granseal behind shopkeeper's counter, coord=(6|18))
|0xF6A1-5|00DD|0221|Chest emptied (Vigor Ball, on outskirts of Elven Town, coord=(2|3))
|.|.|.|.
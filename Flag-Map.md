### Flag Map

All flags are stored from the address 0xF686 (=0xFFF686) to 0xF705 (=0xFFF705) in RAM. Each byte in memory is considered 8 bits.
Each flag requires 1 bit of memory. All flags are therefore stored from the least significant (= zeroth = rightmost) bit to the most significant (= seventh = leftmost) bit in each byte. The index of any flag is at the same time the bit address of this flag counted up from the zeroth bit at the byte address 0xFFF686. A flag is set, if the corresponding bit value is 1.

Example: As soon as you choose the difficulty HARD at the game start, the flag "difficulty 1" with the index number 78 (in decimal) is set. 78 divided by 8 gives 9 remainder 6. To get the RAM address of this flag add 9 bytes (in hex) to 0xFFF686 (receive 0xFFF68F) and then add 6 bits (in hex) (receive 0xFFF68F-6). If the byte at 0xFFF68F was 00000000 in binary form before, setting the flag will change this byte to 01000000. As the binary number 01000000 is 40 in hexadecimal, setting the difficulty 1 flag means to add the hex byte value 40 to the previous hex byte value stored at the RAM address 0xFFF68F.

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
|0xF6B6-2..0xF6B7-7 |182..18F|0386..0399|In battle cutscene has played (region activated; 10 flags unused)
|0xF6B8-0..0xF6BE-1 |190..1C1|0400..0449|Battle has been unlocked (cleared after completing the battle; 5 flags unused)
|0xF6BE-2..0xF6C4-3 |1C2..1F3|0450..0499|Intro cutscene of battle has played (5 flags unused)
|0xF6C4-4..0xF6CA-5 |1F4..225|0500..0549|Battle has been completed (= start of after battle cutscene; 5 flags unused)
|0xF6CA-6..0xF6D0-7 |226..257|0550..0599|unused flags (= 50 potential battle flags)
|0xF6D1-0..0xF702-7 |258..3E7|0600..0999|Story events have taken place (285 flags unused)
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
|0xF696-0|0080|0128|Vase emptied (Medical Herb, in Granseal school basement)
|0xF696-1|0081|0129|Chest emptied (Medical Herb, in Granseal castle)
|0xF696-2|0082|0130|Chest emptied (Angel Wing, in Granseal castle)
|0xF696-3|0083|0131|Chest emptied (Antidote, in Granseal castle)
|0xF696-4|0084|0132|Search point emptied (Mithril, behind Ancient Tower)
|0xF696-5|0085|0133|Chest emptied (Power Water, in Ancient Shrine south of Granseal)
|0xF696-6|0086|0134|Vase emptied (Healing Seed, in Yeel's first house)
|0xF696-7|0087|0135|Chest emptied (Antidote, in Hawel's house)
|0xF697-0|0088|0136|Chest emptied (Healing Drop, in Hawel's house)
|0xF697-1|0089|0137|Chest emptied (Fairy Powder, in Galam Castle's treasure room)
|0xF697-2|008A|0138|Chest emptied (Healing Water, in Galam Castle's treasure room)
|0xF697-3|008B|0139|Barrel emptied (Quick Chicken, on Granseal ship's upper deck)
|0xF697-4|008C|0140|Barrel emptied (Medical Herb, on Granseal ship's lower deck)
|0xF697-5|008D|0141|Barrel emptied (Healing Seed, in New Granseal's unfinished house)
|0xF697-6|008E|0142|Barrel emptied (Cheerful Bread, in New Granseal Castle)
|0xF697-7|008F|0143|Emblem emptied (Warrior Pride, in New Granseal's headquarters)
|0xF698-0|0090|0144|Vase emptied (Bright Honey, in Ribble)
|0xF698-1|0091|0145|Sandbox emptied (Mithril, in Ribble)
|0xF698-2|0092|0146|Chest emptied (Silver Tank, in the Cave of Darkness)
|0xF698-3|0093|0147|Chest emptied (Achilles Sword, in Ribble in Ancient ruins under the tree)
|0xF698-4|0094|0148|Barrel emptied (Protect Milk, in Polca in blacksmith's house)
|0xF698-5|0095|0149|Vase emptied (Quick Ring, in Bedoe)
|0xF698-6|0096|0150|Chest emptied (Steel Sword, in Petro's grandfather's shrine in the far southeast of Parmecia)
|0xF698-7|0097|0151|Chest emptied (Power Water, in Ancient Hall south of Ribble)
|0xF699-0|0098|0152|Chest emptied (Wooden Panel, in Ancient Hall south of Ribble)
|0xF699-1|0099|0153|Barrel emptied (Running Pimento, in Hassan's bar)
|0xF699-2|009A|0154|Barrel emptied (Mithril, in Hassan at the port)
|0xF699-3|009B|0155|Chest emptied (Healing Water, in Taros' Shrine)
|0xF699-4|009C|0156|Fire pit emptied (Dry Stone, in Dwarven Mine)
|0xF699-5|009D|0157|Vase emptied (Fairy Powder, in Elven Town's Inn)
|0xF699-6|009E|0158|Bookshelf emptied (Secret Book, in Elven Town's Inn)
|0xF699-7|009F|0159|Search point emptied (Healing Drop, right side of Harpy Pond)
|0xF69A-0|00A0|0160|Chest emptied (Angel Wing, in underground passage to Devil's Tail)
|0xF69A-1|00A1|0161|Chest emptied (Brave Apple, in underground passage to Devil's Tail)
|0xF69A-2|00A2|0162|Chest emptied (Medical Herb, in underground passage to Devil's Tail)
|0xF69A-3|00A3|0163|Chest emptied (Mithril, in underground passage to Devil's Tail)
|0xF69A-4|00A4|0164|Chest emptied (Healing Rain, outside moat of Creed's Mansion)
|0xF69A-5|00A5|0165|Plant emptied (Antidote, in garden of Creed's Mansion)
|0xF69A-6|00A6|0166|Plant emptied (Medical Herb, in garden of Creed's Mansion)
|0xF69A-7|00A7|0167|Search point emptied (Running Ring, on the floor near chess desk in Creed's Mansion)
|0xF69B-0|00A8|0168|Chest emptied (Fairy Tear, in North Cave)
|0xF69B-1|00A9|0169|Mountain tip emptied (Mithril, in North Parmecia between Tristan and Moun)
|0xF69B-2|00AA|0170|Barrel emptied (Bright Honey, in Ketto)
|0xF69B-3|00AB|0171|Barrel emptied (Healing Water, in Ketto)
|0xF69B-4|00AC|0172|Vase emptied (Cheerful Bread, in Pacalon)
|0xF69B-5|00AD|0173|Vase emptied (Medical Herb, in Pacalon)
|0xF69B-6|00AE|0174|Barrel emptied (Fairy Powder, in Pacalon Castle)
|0xF69B-7|00AF|0175|Wall emptied (Pegasus Wing, in Pacalon Castle)
|0xF69C-0|00B0|0176|Chest emptied (Mithril, in Pacalon Castle's treasure room)
|0xF69C-1|00B1|0177|Chest emptied (Protect Milk, in Caverns of Tristan)
|0xF69C-2|00B2|0178|Chest emptied (Healing Seed, in Caverns of Tristan)    
|0xF69C-3|00B3|0179|Chest emptied (Shining Ball, outside of Mitula's Shrine)
|0xF69C-4|00B4|0180|Chest emptied (Critical Sword, inside of Mitula's Shrine)
|0xF69C-5|00B5|0181|Chest emptied (Power Water, inside of Mitula's Shrine)
|0xF69C-6|00B6|0182|Chest emptied (Healing Seed, inside of Mitula's Shrine)
|0xF69C-7|00B7|0183|Vase emptied (Running Pimento, underground passage of Moun)
|0xF69D-0|00B8|0184|Barrel emptied (Angel Wing, underground passage of Moun)
|0xF69D-1|00B9|0185|Chest emptied (Nazca Cannon, inside of Nazca Ship)
|0xF69D-2|00BA|0186|Tree emptied (Vigor Ball, outside of Sheela's Dojo)
|0xF69D-3|00BB|0187|Vase emptied (Brave Apple, Sheela's Dojo)
|0xF69D-4|00BC|0188|Mountain emptied (Mithril, east of the Dark Cave)
|0xF69D-5|00BD|0189|Chest emptied (Mithril, on outskirts of Sheela's Dojo)
|0xF69D-6|00BE|0190|Chest emptied (Blizzard, in Roft)
|0xF69D-7|00BF|0191|Chest emptied (Healing Drop, in Roft)
|0xF69E-0|00C0|0192|Chest emptied (Valkyrie, on Prism Flower battlefield)
|0xF69E-1|00C1|0193|Chest emptied (White Ring, in Dwarven Village)
|0xF69E-2|00C2|0194|Chest emptied (Healing Water, in Dwarven Village)
|0xF69E-3|00C3|0195|Vase emptied (Demon Rod, underground of Dwarven Village)
|0xF69E-4|00C4|0196|Chest emptied (Quick Chicken, underground of Yeel)
|0xF69E-5|00C5|0197|Chest emptied (Evil Knuckles, underground of Yeel)
|0xF69E-6|00C6|0198|Chest emptied (Evil Axe, in Ancient Shrine south of Granseal)
|0xF69E-7|00C7|0199|Devil's Head emptied (Evil Lance, from behind the Statue)
|0xF69F-0|00C8|0200|Bush emptied (Evil Shot, near the portcullis in Galam)
|0xF69F-1|00C9|0201|Chest emptied (Mithril, on outskirts of Hassan)
|0xF69F-2|00CA|0202|Chest emptied (Mithril, on outskirts of Elven Town)
|0xF69F-3|00CB|0203|Chest emptied (Healing Seed, in Caverns of Tristan)  
|0xF69F-4|00CC|0204|Chest emptied (Mithril, inside Mitula's Shrine)
|0xF69F-5|00CD|0205|Table emptied (Chirrup Sandals, in Galam's jail)
|0xF69F-6|00CE|0206|Wall emptied (Mithril, in Galam Jail's tunnel)
|0xF69F-7|00CF|0207|Chest emptied (Medical Herb, in doubleshop in Galam)
|0xF6A0-0|00D0|0208|Chest emptied (Medical Herb, in doubleshop in Galam)
|0xF6A0-1|00D1|0209|Barrel emptied (Antidote, in New Granseal in southwest house)     
|0xF6A0-2|00D2|0210|Chest emptied (Angel Wing, in New Granseal's item shop)
|0xF6A0-3|00D3|0211|Chest emptied (Healing Drop, in New Granseal's weapon shop)
|0xF6A0-4|00D4|0212|Chest emptied (Cotton Balloon, on chessboard in Desktop Kingdom)
|0xF6A0-5|00D5|0213|Mountain tip emptied (Mithril, in the cave south of Granseal)
|0xF6A0-6|00D6|0214|Mountain emptied (Mithril, north of Devil's Tail)
|0xF6A0-7|00D7|0215|Chest emptied (Right of Hope, on Fairy Woods battle field)
|0xF6A1-0|00D8|0216|Chest emptied (Life Ring, on Fairy Woods battle field)
|0xF6A1-1|00D9|0217|Hole emptied (Mithril, near Granseal Castle during earthquake)
|0xF6A1-2|00DA|0218|unused flag
|0xF6A1-3|00DB|0219|unused flag
|0xF6A1-4|00DC|0220|Chest emptied (Item nothing, in Granseal behind shopkeeper's counter)
|0xF6A1-5|00DD|0221|Chest emptied (Vigor Ball, on outskirts of Elven Town)
|.|.|.|.
|0xF6A1-6..0xF6A5-7|0DE..0FF|0222..0255|unused flags (= 34 potential flags for chests, barrels or vases)
|.|.|.|.
|0xF6A6-0|0100|0256|A woman in Granseal Castle has asked Bowie if he has heard a strange noise (= temp flag 00); also two soldiers didn't let Bowie leave Granseal Castle before Sir Astral hasn't exorcized King Granseal; also a Granseal's soldier has admitted that he hates fighting and that he has almost forgotten how to fight; also the Minister of Granseal has questioned legends about the Ancient Tower; also a Galam Castle's servant has heard that Lemon and King Galam are arguing; also Rohde standing in front of the blocked cave has sent Bowie (the fool) to bring the forgotten dynamite; also a guard in the path from Granseal's Castle to Ancient Tower has said that this path leads to the Ancient Tower; also the guard in the path to Ancient Tower has moved to the side and the 1st battle has been unlocked; also Sir Astral had to stay in New Granseal's Castle, so that he thought he never would see Volcanon; also the Mayor of Ribble has told Bowie about Parmecia's ancestors who came from Rune in the south east; also the historian Paseran from Ribble has spoken at the entrance of the Ancient Hall; also Rick has joined the force at the entrance of Hassan; also a villager in Polca has doubted Bowie came through the cave; also the old man has mistaken Bowie for his grandson Petro; also a woman in Desktop Kingdom has said that the Cotton Balloon is a very special treasure; also the path from Parmecia to Grans Island has appeared; also Ketto's priest has said that he can't open his church; also Peter has asked Sir Astral after landing if he is alright; also a villager from Roft has regretted not having flown on the Nazca Ship and has learned that this plane crashed
|0xF6A6-1|0101|0257|The guard of Granseal's entrance has insulted Bowie an unruly boy (= temp flag 01); also a Granseal's soldier has said that Galam and Granseal are allies and has asked if guarding the country is necessary; also a soldier in Granseal Castle has told that Sir Astral is sleeping in the King's Bedroom; also a servant in the dress room of the Granseal Castle has screamed while Bowie entered; also the Princess Elis has thanked Bowie for saving King Granseal's life and she has promised to take care of Sir Astral; also the ship crashed into Parmecia's shore and Bowie has brought up a plank onto deck; also a villager of Polca has exclaimed that Mount Volcano has erupted; also the old man has invited Bowie to come into his shrine in east Parmecia; also Ketto's weapon merchant has stated that he can no longer sell weapons because of the devils; also a Paladin in Pacalon Castle has doubted the need of combat practice; also Sir Astral has told everyone to leave the crashed ancient plane; also a villager in Roft has called the devils cruel for killing Petro and has asked Bowie to defeat the devils
|0xF6A6-2|0102|0258|A guard of Granseal Castle has forbidden Bowie to enter the Castle (= temp flag 02); also a Granseal Castle's guard has said that weapons are stored next to him; also Sir Astral has asked Bowie in Granseal Castle if he is going to see Mr. Hawel and has said _I trust you, son._; also the guy at the entrance of Ribble has called Bowie a spy and has run away; also the old man has decided to leave his shrine and to accompany Bowie to the magic tunnel; also the guard of Desktop Kingdom has warned Bowie about the dangerous Floor World; also the initial scene on entering Roft has played
|0xF6A6-3|0103|0259|Another guard of Granseal Castle has forbidden Bowie to enter the Castle (= temp flag 03); also a Granseal Castle's guard has shown King Granseal's public room and has remarked that Bowie was too young to work for the king; also the Minister of Granseal has told having seen how a devil has entered King Granseal's body
|0xF6A6-4|0104|0260|Sarah has taken her place in Granseal's school (= temp flag 04); also a Granseal Castle's guard has admitted seeing Sir Astral walking into King's bedroom; also a Granseal Castle's guard in King's bedroom has asked Bowie to stop the possessed king; also a guard has said in Granseal Castle that princess Elis hasn't rested since the King collapsed; also the mayor of Polca has begged Bowie to take Oddler with him; also Zynk has walked and thought in Roft after Petro's death
|0xF6A6-5|0105|0261|Sir Astral has asked Bowie in school basement for his opinion on the last night's storm (= temp flag 05); also an old adviser of King Granseal has asked what was wrong with the King because he is usually down at that time; also a guard of Granseal Castle has admitted he didn't think the possessed king of Granseal could be so strong; also Oddler has asked Bowie in Polca not to kill him
|0xF6A6-6|0106|0262|A busy servant of Granseal Castle has complained about the lazy soldiers (= temp flag 06); also a guard of Granseal Castle has forbidden Princess Elis to go up to her posessed father; also the mayor of Polca has asked Bowie a second time to take Oddler with him
|0xF6A6-7|0107|0263|A messenger from Galam has spoken in Granseal Castle (= temp flag 07)
|0xF6A7-0|0108|0264|unused flag (= temp flag 08)
|0xF6A7-1|0109|0265|unused flag (= temp flag 09)
|0xF6A7-2|010A|0266|unused flag (= temp flag 0A)
|0xF6A7-3|010B|0267|unused flag (= temp flag 0B)
|0xF6A7-4|010C|0268|unused flag (= temp flag 0C)
|0xF6A7-5|010D|0269|unused flag (= temp flag 0D)
|0xF6A7-6|010E|0270|unused flag (= temp flag 0E)
|0xF6A7-7|010F|0271|unused flag (= temp flag 0F)
|0xF6A8-0|0110|0272|unused flag (= temp flag 10)
|0xF6A8-1|0111|0273|unused flag (= temp flag 11)
|0xF6A8-2|0112|0274|unused flag (= temp flag 12)
|0xF6A8-3|0113|0275|unused flag (= temp flag 13)
|0xF6A8-4|0114|0276|unused flag (= temp flag 14)
|0xF6A8-5|0115|0277|unused flag (= temp flag 15)
|0xF6A8-6|0116|0278|A kid in Granseal has told Bowie that his mother doesn't let him go to the newly opened pet shop (= temp flag 16)
|0xF6A8-7|0117|0279|A villager in Granseal has complained that mainland strangers have opened a pet shop in Granseal (= temp flag 17)
|0xF6A9-0|0118|0280|A villager in Granseal has asked Bowie if he has seen or smelt any sulfur (= temp flag 18)
|.|.|.|.
|0xF6A9-1..0xF6B5-7|119..17F|0281..0383|unused flags (= 103 potential temp flags for Map setups)
|.|.|.|.
|0xF6B6-0|0180|0384|Jewel of Light has been obtained
|0xF6B6-1|0181|0385|Jewel of Evil has been obtained
|.|.|.|.
|0xF6B6-2|0182|0386|Jaro has switched sides during battle 32
|0xF6B6-3|0183|0387|First set of floor tiles has disappeared in the Oddeye battle 40
|0xF6B6-4|0184|0388|Second set of floor tiles has disappeared in the Oddeye battle 40
|0xF6B6-5|0185|0389|unused flag
|0xF6B6-6|0186|0390|unused flag
|0xF6B6-7|0187|0391|unused flag
|0xF6B7-0|0188|0392|unused flag
|0xF6B7-1|0189|0393|unused flag
|0xF6B7-2|018A|0394|unused flag
|0xF6B7-3|018B|0395|unused flag
|0xF6B7-4|018C|0396|unused flag
|0xF6B7-5|018D|0397|unused flag
|0xF6B7-6|018E|0398|unused flag
|0xF6B7-7|018F|0399|The game has been first time saved (in church by player or automatically after first battle's cutscene)
|.|.|.|.
|0xF6B8-0|0190|0400|Battle 0 has been unlocked (cleared after the battle)
|0xF6B8-1|0191|0401|Battle 1 has been unlocked (cleared after the battle)
|0xF6B8-2|0192|0402|Battle 2 has been unlocked (cleared after the battle)
|0xF6B8-3|0193|0403|Battle 3 has been unlocked (cleared after the battle)
|0xF6B8-4|0194|0404|Battle 4 has been unlocked (cleared after the battle)
|0xF6B8-5|0195|0405|Battle 5 has been unlocked (cleared after the battle)
|0xF6B8-6|0196|0406|Battle 6 has been unlocked (cleared after the battle)
|0xF6B8-7|0197|0407|Battle 7 has been unlocked (cleared after the battle)
|0xF6B9-0|0198|0408|Battle 8 has been unlocked (cleared after the battle)
|0xF6B9-1|0199|0409|Battle 9 has been unlocked (cleared after the battle)
|0xF6B9-2|019A|0410|Battle 10 has been unlocked (cleared after the battle)
|0xF6B9-3|019B|0411|Battle 11 has been unlocked (cleared after the battle)
|0xF6B9-4|019C|0412|Battle 12 has been unlocked (cleared after the battle)
|0xF6B9-5|019D|0413|Battle 13 has been unlocked (cleared after the battle)
|0xF6B9-6|019E|0414|Battle 14 has been unlocked (cleared after the battle)
|0xF6B9-7|019F|0415|Battle 15 has been unlocked (cleared after the battle)
|0xF6BA-0|01A0|0416|Battle 16 has been unlocked (cleared after the battle)
|0xF6BA-1|01A1|0417|Battle 17 has been unlocked (cleared after the battle)
|0xF6BA-2|01A2|0418|Battle 18 has been unlocked (cleared after the battle)
|0xF6BA-3|01A3|0419|Battle 19 has been unlocked (cleared after the battle)
|0xF6BA-4|01A4|0420|Battle 20 has been unlocked (cleared after the battle)
|0xF6BA-5|01A5|0421|Battle 21 has been unlocked (cleared after the battle)
|0xF6BA-6|01A6|0422|Battle 22 has been unlocked (cleared after the battle)
|0xF6BA-7|01A7|0423|Battle 23 has been unlocked (cleared after the battle)
|0xF6BB-0|01A8|0424|Battle 24 has been unlocked (cleared after the battle)
|0xF6BB-1|01A9|0425|Battle 25 has been unlocked (cleared after the battle)
|0xF6BB-2|01AA|0426|Battle 26 has been unlocked (cleared after the battle)
|0xF6BB-3|01AB|0427|Battle 27 has been unlocked (cleared after the battle)
|0xF6BB-4|01AC|0428|Battle 28 has been unlocked (cleared after the battle)
|0xF6BB-5|01AD|0429|Battle 29 has been unlocked (cleared after the battle)
|0xF6BB-6|01AE|0430|Battle 30 has been unlocked (cleared after the battle)
|0xF6BB-7|01AF|0431|Battle 31 has been unlocked (cleared after the battle)
|0xF6BC-0|01B0|0432|Battle 32 has been unlocked (cleared after the battle)
|0xF6BC-1|01B1|0433|Battle 33 has been unlocked (cleared after the battle)
|0xF6BC-2|01B2|0434|Battle 34 has been unlocked (cleared after the battle)
|0xF6BC-3|01B3|0435|Battle 35 has been unlocked (cleared after the battle)
|0xF6BC-4|01B4|0436|Battle 36 has been unlocked (cleared after the battle)
|0xF6BC-5|01B5|0437|Battle 37 has been unlocked (cleared after the battle)
|0xF6BC-6|01B6|0438|Battle 38 has been unlocked (cleared after the battle)
|0xF6BC-7|01B7|0439|Battle 39 has been unlocked (cleared after the battle)
|0xF6BD-0|01B8|0440|Battle 40 has been unlocked (cleared after the battle)
|0xF6BD-1|01B9|0441|Battle 41 has been unlocked (cleared after the battle)
|0xF6BD-2|01BA|0442|Battle 42 has been unlocked (cleared after the battle)
|0xF6BD-3|01BB|0443|Battle 43 has been unlocked (cleared after the battle)
|0xF6BD-4|01BC|0444|Battle 44 has been unlocked (cleared after the battle)
|0xF6BD-5|01BD|0445|unused flag (= potential flag to unlock another battle)
|0xF6BD-6|01BE|0446|unused flag (= potential flag to unlock another battle)
|0xF6BD-7|01BF|0447|unused flag (= potential flag to unlock another battle)
|0xF6BE-0|01C0|0448|unused flag (= potential flag to unlock another battle)
|0xF6BE-1|01C1|0449|unused flag (= potential flag to unlock another battle)
|.|.|.|.
|0xF6BE-2|01C2|0450|Intro cutscene of Battle 0 (= All Bosses Bonus Battle) has played
|0xF6BE-3|01C3|0451|Intro cutscene of Battle 1 has played
|0xF6BE-4|01C4|0452|Intro cutscene of Battle 2 has played
|0xF6BE-5|01C5|0453|Intro cutscene of Battle 3 has played
|0xF6BE-6|01C6|0454|Intro cutscene of Battle 4 has played
|0xF6BE-7|01C7|0455|Intro cutscene of Battle 5 has played
|0xF6BF-0|01C8|0456|Intro cutscene of Battle 6 has played
|0xF6BF-1|01C9|0457|Intro cutscene of Battle 7 has played
|0xF6BF-2|01CA|0458|Intro cutscene of Battle 8 has played
|0xF6BF-3|01CB|0459|Intro cutscene of Battle 9 has played
|0xF6BF-4|01CC|0460|Intro cutscene of Battle 10 has played
|0xF6BF-5|01CD|0461|Intro cutscene of Battle 11 has played
|0xF6BF-6|01CE|0462|Intro cutscene of Battle 12 has played
|0xF6BF-7|01CF|0463|Intro cutscene of Battle 13 has played
|0xF6C0-0|01D0|0464|Intro cutscene of Battle 14 has played
|0xF6C0-1|01D1|0465|Intro cutscene of Battle 15 has played
|0xF6C0-2|01D2|0466|Intro cutscene of Battle 16 has played
|0xF6C0-3|01D3|0467|Intro cutscene of Battle 17 has played
|0xF6C0-4|01D4|0468|Intro cutscene of Battle 18 has played
|0xF6C0-5|01D5|0469|Intro cutscene of Battle 19 has played
|0xF6C0-6|01D6|0470|Intro cutscene of Battle 20 has played
|0xF6C0-7|01D7|0471|Intro cutscene of Battle 21 has played
|0xF6C1-0|01D8|0472|Intro cutscene of Battle 22 has played
|0xF6C1-1|01D9|0473|Intro cutscene of Battle 23 has played
|0xF6C1-2|01DA|0474|Intro cutscene of Battle 24 has played
|0xF6C1-3|01DB|0475|Intro cutscene of Battle 25 has played
|0xF6C1-4|01DC|0476|Intro cutscene of Battle 26 has played
|0xF6C1-5|01DD|0477|Intro cutscene of Battle 27 has played
|0xF6C1-6|01DE|0478|Intro cutscene of Battle 28 has played
|0xF6C1-7|01DF|0479|Intro cutscene of Battle 29 has played
|0xF6C2-0|01E0|0480|Intro cutscene of Battle 30 has played
|0xF6C2-1|01E1|0481|Intro cutscene of Battle 31 has played
|0xF6C2-2|01E2|0482|Intro cutscene of Battle 32 has played
|0xF6C2-3|01E3|0483|Intro cutscene of Battle 33 has played
|0xF6C2-4|01E4|0484|Intro cutscene of Battle 34 has played
|0xF6C2-5|01E5|0485|Intro cutscene of Battle 35 has played
|0xF6C2-6|01E6|0486|Intro cutscene of Battle 36 has played
|0xF6C2-7|01E7|0487|Intro cutscene of Battle 37 has played
|0xF6C3-0|01E8|0488|Intro cutscene of Battle 38 has played
|0xF6C3-1|01E9|0489|Intro cutscene of Battle 39 has played
|0xF6C3-2|01EA|0490|Intro cutscene of Battle 40 has played
|0xF6C3-3|01EB|0491|Intro cutscene of Battle 41 has played
|0xF6C3-4|01EC|0492|Intro cutscene of Battle 42 has played
|0xF6C3-5|01ED|0493|Intro cutscene of Battle 43 has played
|0xF6C3-6|01EE|0494|Intro cutscene of Battle 44 (=Fairy Woods Secret Battle) has played
|0xF6C3-7|01EF|0495|unused flag (= potential flag to play intro cutscene of another battle)
|0xF6C4-0|01F0|0496|unused flag (= potential flag to play intro cutscene of another battle)
|0xF6C4-1|01F1|0497|unused flag (= potential flag to play intro cutscene of another battle)
|0xF6C4-2|01F2|0498|unused flag (= potential flag to play intro cutscene of another battle)
|0xF6C4-3|01F3|0499|unused flag (= potential flag to play intro cutscene of another battle)
|.|.|.|.
|0xF6C4-4|01F4|0500|Battle 0 has been completed
|0xF6C4-5|01F5|0501|Battle 1 has been completed
|0xF6C4-6|01F6|0502|Battle 2 has been completed
|0xF6C4-7|01F7|0503|Battle 3 has been completed
|0xF6C5-0|01F8|0504|Battle 4 has been completed
|0xF6C5-1|01F9|0505|Battle 5 has been completed
|0xF6C5-2|01FA|0506|Battle 6 has been completed (also the entrance to the basement of the Ancient Tower has been opened)
|0xF6C5-3|01FB|0507|Battle 7 has been completed
|0xF6C5-4|01FC|0508|Battle 8 has been completed (also the whole village of Granseal has sunk into a huge crater (Arc Valley) and a statue of a devil's head has appeared nearby)
|0xF6C5-5|01FD|0509|Battle 9 has been completed
|0xF6C5-6|01FE|0510|Battle 10 has been completed
|0xF6C5-7|01FF|0511|Battle 11 has been completed
|0xF6C6-0|0200|0512|Battle 12 has been completed
|0xF6C6-1|0201|0513|Battle 13 has been completed
|0xF6C6-2|0202|0514|Battle 14 has been completed
|0xF6C6-3|0203|0515|Battle 15 has been completed
|0xF6C6-4|0204|0516|Battle 16 has been completed
|0xF6C6-5|0205|0517|Battle 17 has been completed
|0xF6C6-6|0206|0518|Battle 18 has been completed
|0xF6C6-7|0207|0519|Battle 19 has been completed
|0xF6C7-0|0208|0520|Battle 20 has been completed
|0xF6C7-1|0209|0521|Battle 21 has been completed
|0xF6C7-2|020A|0522|Battle 22 has been completed (also a chest with the cotton balloon in it has appeared on the chessboard)
|0xF6C7-3|020B|0523|Battle 23 has been completed
|0xF6C7-4|020C|0524|Battle 24 has been completed
|0xF6C7-5|020D|0525|Battle 25 has been completed
|0xF6C7-6|020E|0526|Battle 26 has been completed
|0xF6C7-7|020F|0527|Battle 27 has been completed
|0xF6C8-0|0210|0528|Battle 28 has been completed
|0xF6C8-1|0211|0529|Battle 29 has been completed
|0xF6C8-2|0212|0530|Battle 30 has been completed (also the overworld map around Pacalon has switched from dry to wet; the Pacalon Village map has got puddles)
|0xF6C8-3|0213|0531|Battle 31 has been completed
|0xF6C8-4|0214|0532|Battle 32 has been completed
|0xF6C8-5|0215|0533|Battle 33 has been completed
|0xF6C8-6|0216|0534|Battle 34 has been completed
|0xF6C8-7|0217|0535|Battle 35 has been completed
|0xF6C9-0|0218|0536|Battle 36 has been completed
|0xF6C9-1|0219|0537|Battle 37 has been completed
|0xF6C9-2|021A|0538|Battle 38 has been completed
|0xF6C9-3|021B|0539|Battle 39 has been completed
|0xF6C9-4|021C|0540|Battle 40 has been completed
|0xF6C9-5|021D|0541|Battle 41 has been completed
|0xF6C9-6|021E|0542|Battle 42 has been completed (also Zeon has opened the back wall of the Ancient tower to the Arc Valley)
|0xF6C9-7|021F|0543|Battle 43 has been completed
|0xF6CA-0|0220|0544|Battle 44 has been completed (cleared after leaving the battle field)
|0xF6CA-1|0221|0545|unused flag (= potential flag to complete another battle)
|0xF6CA-2|0222|0546|unused flag (= potential flag to complete another battle)
|0xF6CA-3|0223|0547|unused flag (= potential flag to complete another battle)
|0xF6CA-4|0224|0548|unused flag (= potential flag to complete another battle)
|0xF6CA-5|0225|0549|unused flag (= potential flag to complete another battle)
|.|.|.|.
|0xF6CA-6..0xF6D0-7|226..257|0550..0599|unused flags (= 50 potential battle flags)
|.|.|.|.
|0xF6D1-0|0258|0600|Bowie has agreed to go into Granseal Castle
|0xF6D1-1|0259|0601|Bowie has been intercepted by his mother going downstairs
|0xF6D1-2|025A|0602|Bowie has talked to Sir Astral a second time in school basement
|0xF6D1-3|025B|0603|Messenger scene has played in school and Bowie disagreed to go into Granseal Castle
|0xF6D1-4|025C|0604|The guards have allowed Bowie into Granseal Castle
|0xF6D1-5|025D|0605|Cutscene in King's bedroom has played and Sir Astral has left the room
|0xF6D1-6|025E|0606|unused flag
|0xF6D1-7|025F|0607|Bowie has talked to Sir Astral about going to the Ancient Tower and disagreed
|0xF6D2-0|0260|0608|Bowie has agreed to go to the Ancient Tower with Sir Astral
|0xF6D2-1|0261|0609|Sir Astral has exorcised the Gizmo out of King Granseal
|0xF6D2-2|0262|0610|Bowie has agreed to go to see Hawel according to the royal order
|0xF6D2-3|0263|0611|Bowie has awakened in a cell in Galam's jail (The flag 663 mustn't be set before!; also the Galam Drawbridge has been lowered)
|0xF6D2-4|0264|0612|The historian Hawel has told Bowie that Granseal is lost because of the broken seal and then has died in his house from his injuries
|0xF6D2-5|0265|0613|unused flag
|0xF6D2-6|0266|0614|unused flag
|0xF6D2-7|0267|0615|unused flag
|0xF6D3-0|0268|0616|unused flag
|0xF6D3-1|0269|0617|unused flag
|0xF6D3-2|026A|0618|unused flag
|0xF6D3-3|026B|0619|unused flag
|0xF6D3-4|026C|0620|Sir Astral has talked Lemon into heading to the Ancient Tower, because King Galam lied about the war
|0xF6D3-5|026D|0621|King Granseal and his Minister have decided to accompany Bowie to the tower
|0xF6D3-6|026E|0622|Sir Astral has ordered Bowie to escape from Granseal Castle
|0xF6D3-7|026F|0623|Sir Astral has noticed that everyone left Granseal Castle safely
|0xF6D4-0|0270|0624|Waiting soldiers have been fallen into a huge chasm in front of Granseal Castle
|0xF6D4-1|0271|0625|unused flag
|0xF6D4-2|0272|0626|unused flag
|0xF6D4-3|0273|0627|unused flag
|0xF6D4-4|0274|0628|unused flag
|0xF6D4-5|0275|0629|unused flag
|0xF6D4-6|0276|0630|unused flag
|0xF6D4-7|0277|0631|unused flag
|0xF6D5-0|0278|0632|unused flag
|0xF6D5-1|0279|0633|unused flag
|0xF6D5-2|027A|0634|unused flag
|0xF6D5-3|027B|0635|unused flag
|0xF6D5-4|027C|0636|unused flag
|0xF6D5-5|027D|0637|unused flag
|0xF6D5-6|027E|0638|unused flag
|0xF6D5-7|027F|0639|unused flag
|0xF6D6-0|0280|0640|King Galam has kidnapped the Princess and Bowie has snatched the Jewel of Evil from him (cleared after leaving the port by ship; also the map Granseal has switched to map Granseal earthquake)
|0xF6D6-1|0281|0641|unused flag
|0xF6D6-2|0282|0642|unused flag
|0xF6D6-3|0283|0643|unused flag
|0xF6D6-4|0284|0644|unused flag
|0xF6D6-5|0285|0645|unused flag
|0xF6D6-6|0286|0646|unused flag
|0xF6D6-7|0287|0647|unused flag
|0xF6D7-0|0288|0648|unused flag
|0xF6D7-1|0289|0649|unused flag
|0xF6D7-2|028A|0650|The historian Hawel has told Bowie that Granseal is lost because of the broken seal and then has died in his house from his injuries
|0xF6D7-3|028B|0651|unused flag
|0xF6D7-4|028C|0652|unused flag
|0xF6D7-5|028D|0653|unused flag
|0xF6D7-6|028E|0654|unused flag
|0xF6D7-7|028F|0655|unused flag
|0xF6D8-0|0290|0656|unused flag
|0xF6D8-1|0291|0657|unused flag
|0xF6D8-2|0292|0658|unused flag
|0xF6D8-3|0293|0659|unused flag
|0xF6D8-4|0294|0660|Bowie has awakened in a cell in Galam's jail
|0xF6D8-5|0295|0661|Slade has unlocked the cell doors in Galam's jail and Sarah has accused him of the momentous theft of the jewels
|0xF6D8-6|0296|0662|Bowie has tried to go upstairs in Galam's jail and Slade opened the secret tunnel
|0xF6D8-7|0297|0663|King Galam and Lemon have left Galam with their army to wage war against Granseal
|0xF6D9-0|0298|0664|Galam guards have catched Bowie and his force sneaking around in the Castle (before battle 5)
|0xF6D9-1|0299|0665|unused flag
|0xF6D9-2|029A|0666|unused flag
|0xF6D9-3|029B|0667|unused flag
|0xF6D9-4|029C|0668|unused flag
|0xF6D9-5|029D|0669|unused flag
|0xF6D9-6|029E|0670|unused flag
|0xF6D9-7|029F|0671|unused flag
|0xF6DA-0|02A0|0672|unused flag
|0xF6DA-1|02A1|0673|unused flag
|0xF6DA-2|02A2|0674|unused flag
|0xF6DA-3|02A3|0675|unused flag
|0xF6DA-4|02A4|0676|unused flag
|0xF6DA-5|02A5|0677|unused flag
|0xF6DA-6|02A6|0678|unused flag
|0xF6DA-7|02A7|0679|unused flag
|0xF6DB-0|02A8|0680|unused flag
|0xF6DB-1|02A9|0681|unused flag
|0xF6DB-2|02AA|0682|unused flag
|0xF6DB-3|02AB|0683|unused flag
|0xF6DB-4|02AC|0684|unused flag
|0xF6DB-5|02AD|0685|unused flag
|0xF6DB-6|02AE|0686|unused flag
|0xF6DB-7|02AF|0687|unused flag
|0xF6DC-0|02B0|0688|unused flag
|0xF6DC-1|02B1|0689|unused flag
|0xF6DC-2|02B2|0690|unused flag 
|0xF6DC-3|02B3|0691|unused flag
|0xF6DC-4|02B4|0692|unused flag
|0xF6DC-5|02B5|0693|unused flag
|0xF6DC-6|02B6|0694|unused flag
|0xF6DC-7|02B7|0695|unused flag
|0xF6DD-0|02B0|0696|unused flag
|0xF6DD-1|02B0|0697|unused flag
|0xF6DD-2|02B0|0698|unused flag
|0xF6DD-3|02B0|0699|unused flag
|0xF6DD-4|02BC|0700|The Granseal ship has crashed into Parmecia's shore (also Granseal's Minister has ordered to break up the ship and to build New Granseal from the lumber obtained)
|0xF6DD-5|02BD|0701|The boys have tried to catch Peter in New Granseal and the Minister has rescued Peter to the Castle
|0xF6DD-6|02BE|0702|Peter has got a welcome reception at New Granseal Castle and he has decided to follow Bowie to Volcanon (also this flag has unlocked the door to the item shop in New Granseal) 
|0xF6DD-7|02BF|0703|Bowie has brought up the wooden plank onto the Granseal ship's deck (also the guy at the entrance of Ribble has initially thought Bowie was a spy and has run away)
|0xF6DE-0|02C0|0704|unused flag
|0xF6DE-1|02C1|0705|Bowie has automatically entered New Granseal after it was built
|0xF6DE-2|02C2|0706|A sailor and a soldier have talked about a strange new animal (= Peter) in New Granseal
|0xF6DE-3|02C3|0707|New Granseal has been built after one year of hard work
|0xF6DE-4|02C4|0708|The mayor of Ribble has accused Bowie of coming to Ribble with warlike intent
|0xF6DE-5|02C5|0709|The doors of Ribble's houses have been unlocked after talking to the mayor of Ribble
|0xF6DE-6|02C6|0710|Oddler has wandered down from the Mount Volcano
|0xF6DE-7|02C7|0711|Bowie has dislodged the tortoise in Polca and it has turned into a fairy (also set after Peter and Bowie have spoken with Volcanon in case the player previously missed the turtle)
|0xF6DF-0|02C8|0712|Peter has asked after the battle 12 on Mount Volcano near Bedoe, why the monsters have been waiting for Bowie
|0xF6DF-1|02C9|0713|The devils have been searching for injured Oddler on Mount Volcano near Bedoe before battle 12 has played
|0xF6DF-2|02CA|0714|Battle 12 on Mount Volcano near Bedoe has been won
|0xF6DF-3|02CB|0715|The bird guards of Bedoe have been killed in Polca after Bowie has returned from Bedoe
|0xF6DF-4|02CC|0716|Bowie's raft-giving conversation with the mayor in Polca has taken place
|0xF6DF-5|02CD|0717|The mayor of Polca has tried for the first time to have Bowie take Oddler with him (Peter declined)
|0xF6DF-6|02CE|0718|Oddler has run after Bowie as he wanted to leave Polca and tagged along
|0xF6DF-7|02CF|0719|The bird guards at the entrance of Bedoe initially didn't allow Bowie to enter Bedoe
|0xF6E0-0|02D0|0720|The King of Bedoe has given orders to his soldiers and then they have dispersed
|0xF6E0-1|02D1|0721|Bowie has spoken with King Bedoe
|0xF6E0-2|02D2|0722|Peter and Bowie have spoken with Volcanon
|0xF6E0-3|02D3|0723|A hatchling in Bedoe has shown Bowie how he can almost fly
|0xF6E0-4|02D4|0724|Young Screech has fallen on Bowie in Bedoe and this is how Bowie saved his life
|0xF6E0-5|02D5|0725|Bowie has agreed to Rohde in Hassan to go with him to get the Caravan
|0xF6E0-6|02D6|0726|Bowie has talked to the priest in upstairs Hassan
|0xF6E0-7|02D7|0727|Bowie has presented the Achilles Sword to Rohde in Hassan
|0xF6E1-0|02D8|0728|The old man has told Bowie that his family has owned the Sky Orb for a long time and that his grandson Petro has taken it to Grans Island
|0xF6E1-1|02D9|0729|The old man has decided to accompany Bowie to show him the Ancient Magic Tunnel and to search for the Sky Orb on Grans Island
|0xF6E1-2|02DA|0730|The old man has opened the door to the Ancient Hall
|0xF6E1-3|02DB|0731|Bowie has opened the tree in Ribble using the wooden panel
|0xF6E1-4|02DC|0732|The old man has failed to open the Ancient Hall's door to the Ancient Tunnel, because Petro has locked it
|0xF6E1-5|02DD|0733|unused flag
|0xF6E1-6|02DE|0734|unused flag
|0xF6E1-7|02DF|0735|unused flag
|0xF6E2-0|02E0|0736|unused flag
|0xF6E2-1|02E1|0737|unused flag
|0xF6E2-2|02E2|0738|unused flag
|0xF6E2-3|02E3|0739|unused flag
|0xF6E2-4|02E4|0740|unused flag
|0xF6E2-5|02E5|0741|unused flag
|0xF6E2-6|02E6|0742|unused flag
|0xF6E2-7|02E7|0743|unused flag
|0xF6E3-0|02E8|0744|unused flag
|0xF6E3-1|02E9|0745|unused flag
|0xF6E3-2|02EA|0746|unused flag
|0xF6E3-3|02EB|0747|unused flag
|0xF6E3-4|02EC|0748|unused flag
|0xF6E3-5|02ED|0749|unused flag
|0xF6E3-6|02EE|0750|Rohde has shot away the blockage at the North Cave using the cannon and the dynamite
|0xF6E3-7|02EF|0751|Elric has opened the passage to Devil's Tail
|0xF6E4-0|02F0|0752|unused flag
|0xF6E4-1|02F1|0753|unused flag
|0xF6E4-2|02F2|0754|unused flag
|0xF6E4-3|02F3|0755|unused flag
|0xF6E4-4|02F4|0756|unused flag
|0xF6E4-5|02F5|0757|unused flag
|0xF6E4-6|02F6|0758|unused flag
|0xF6E4-7|02F7|0759|Bowie has talked to one of the dwarves in the Dwarven Mine near the Elven Town (first time visiting after Taros)
|0xF6E5-0|02F8|0760|The fairy has cured the sick dwarf in the Dwarven Mine (after the events in Creed's mansion)
|0xF6E5-1|02F9|0761|A dwarf has given Bowie the cannon in the Dwarven Mine
|0xF6E5-2|02FA|0762|The fairy has followed Bowie from Creed's Mansion to the Dwarven Mine
|0xF6E5-3|02FB|0763|unused flag
|0xF6E5-4|02FC|0764|unused flag
|0xF6E5-5|02FD|0765|unused flag
|0xF6E5-6|02FE|0766|unused flag
|0xF6E5-7|02FF|0767|unused flag
|0xF6E6-0|0300|0768|unused flag
|0xF6E6-1|0301|0769|unused flag
|0xF6E6-2|0302|0770|unused flag
|0xF6E6-3|0303|0771|unused flag
|0xF6E6-4|0304|0772|unused flag
|0xF6E6-5|0305|0773|unused flag
|0xF6E6-6|0306|0774|Servant Goliath hasn't allowed Bowie to go into the main room of Creed's Mansion for visiting Mr Creed
|0xF6E6-7|0307|0775|unused flag
|0xF6E7-0|0308|0776|Goliath has placed Bowie's force on the Desktop after Bowie's force has touched the magic door and has shrunk
|0xF6E7-1|0309|0777|King Ponpei has ordered Bowie to fight against his chess army
|0xF6E7-2|030A|0778|King Ponpei has delivered the cotton ballon in a chest to Bowie after winning the chess battle
|0xF6E7-3|030B|0779|The Cotton Balloon has popped and Bowie's force has landed in the Floor World
|0xF6E7-4|030C|0780|A man in Floor World has tried to lift the giant ring (= Running Ring)
|0xF6E7-5|030D|0781|Bowie has been surprised by Willard in a side passage of the Floor World
|0xF6E7-6|030E|0782|unused flag
|0xF6E7-7|030F|0783|Creed has restored Bowie's Force to their original size and has went down to the basement
|0xF6E8-0|0310|0784|The Evil Spirit cutscene has played in the basement of Creed's Mansion
|0xF6E8-1|0311|0785|The fairy has followed Bowie from Creed's Mansion to the Dwarven Mine
|0xF6E8-2|0312|0786|Oddler has elected to stay behind at Creed's Mansion
|0xF6E8-3|0313|0787|One of the four Creed's Mansion's force members has joined the force
|0xF6E8-4|0314|0788|unused flag
|0xF6E8-5|0315|0789|unused flag
|0xF6E8-6|0316|0790|unused flag
|0xF6E8-7|0317|0791|unused flag
|0xF6E9-0|0318|0792|unused flag
|0xF6E9-1|0319|0793|unused flag
|0xF6E9-2|031A|0794|unused flag
|0xF6E9-3|031B|0795|unused flag
|0xF6E9-4|031C|0796|unused flag
|0xF6E9-5|031D|0797|unused flag
|0xF6E9-6|031E|0798|Bowie has talked to Rohde in Hassan not having the Achilles Sword                     
|0xF6E9-7|031F|0799|Bowie has agreed at King Bedoe to kill Zeon
|0xF6EA-0|0320|0800|The merchant of Ketto has run to his store
|0xF6EA-1|0321|0801|Zalbard has taunted Bowie from the inside of Mitula's Shrine
|0xF6EA-2|0322|0802|The Evil Spirit cutscene has played in the basement of Creed's Mansion (also some buildings in New Granseal have been finished)
|0xF6EA-3|0323|0803|Bowie's force has returned to New Granseal from Creed's Mansion and was greeted by a soldier near the Castle
|0xF6EA-4|0324|0804|The dwarf near the Weapon Shop in New Granseal has given Bowie Dynamite after returning from Creed and Dwarven Mine
|0xF6EA-5|0325|0805|Sir Astral has joined the force as an adviser after returning to New Granseal from Creed's Mansion
|0xF6EA-6|0326|0806|Janet has joined the force at the entrance of New Granseal after returning from Creed's Mansion
|0xF6EA-7|0327|0807|unused flag
|0xF6EB-0|0328|0808|unused flag
|0xF6EB-1|0329|0809|unused flag
|0xF6EB-2|032A|0810|Bowie has spoken to the shivering and hungry centaur at Pacalon Castle
|0xF6EB-3|032B|0811|Frayja has asked Bowie before battle 31 in Pacalon if he could accompany him to Moun
|0xF6EB-4|032C|0812|unused flag
|0xF6EB-5|032D|0813|unused flag
|0xF6EB-6|032E|0814|unused flag
|0xF6EB-7|032F|0815|unused flag
|0xF6EC-0|0330|0816|unused flag
|0xF6EC-1|0331|0817|unused flag
|0xF6EC-2|0332|0818|unused flag
|0xF6EC-3|0333|0819|unused flag
|0xF6EC-4|0334|0820|Skreech's join scene has played in Tristan before Bowie has left the village
|0xF6EC-5|0335|0821|unused flag
|0xF6EC-6|0336|0822|unused flag
|0xF6EC-7|0337|0823|unused flag
|0xF6ED-0|0338|0824|unused flag
|0xF6ED-1|0339|0825|unused flag
|0xF6ED-2|033A|0826|unused flag
|0xF6ED-3|033B|0827|unused flag
|0xF6ED-4|033C|0828|unused flag
|0xF6ED-5|033D|0829|unused flag
|0xF6ED-6|033E|0830|Gyan's join scene in the underground of Moun has taken place
|0xF6ED-7|033F|0831|Frayja has opened the gate of Moun and has forced his way into the party just before the battle 33 in Moun has begun
|0xF6EE-0|0340|0832|Bowie has talked to the painter in Moun for the first time
|0xF6EE-1|0341|0833|The cutscene "Zynk under the rock" after winning the battle in Moun has played (also the rock to the left of the church has been removed, revealing access to Moun underground)
|0xF6EE-2|0342|0834|Bowie has made the Arm of Golem appear in Moun
|0xF6EE-3|0343|0835|Bowie has picked up the Arm of Golem in Moun
|0xF6EE-4|0344|0836|Zynk has stopped Bowie as he wanted to leave the Moun underground
|0xF6EE-5|0345|0837|unused flag
|0xF6EE-6|0346|0838|unused flag
|0xF6EE-7|0347|0839|unused flag
|0xF6EF-0|0348|0840|The door to Mitula's Shrine has been opened
|0xF6EF-1|0349|0841|Taya's join scene has played inside Mitula's Shrine
|0xF6EF-2|034A|0842|unused flag
|0xF6EF-3|034B|0843|unused flag
|0xF6EF-4|034C|0844|unused flag
|0xF6EF-5|034D|0845|unused flag
|0xF6EF-6|034E|0846|unused flag
|0xF6EF-7|034F|0847|unused flag
|0xF6F0-0|0350|0848|unused flag
|0xF6F0-1|0351|0849|unused flag
|0xF6F0-2|0352|0850|unused flag
|0xF6F0-3|0353|0851|unused flag
|0xF6F0-4|0354|0852|unused flag
|0xF6F0-5|0355|0853|unused flag
|0xF6F0-6|0356|0854|unused flag
|0xF6F0-7|0357|0855|unused flag
|0xF6F1-0|0358|0856|unused flag
|0xF6F1-1|0359|0857|unused flag
|0xF6F1-2|035A|0858|unused flag
|0xF6F1-3|035B|0859|unused flag
|0xF6F1-4|035C|0860|unused flag
|0xF6F1-5|035D|0861|unused flag
|0xF6F1-6|035E|0862|unused flag
|0xF6F1-7|035F|0863|unused flag
|0xF6F2-0|0360|0864|unused flag
|0xF6F2-1|0361|0865|unused flag
|0xF6F2-2|0362|0866|unused flag
|0xF6F2-3|0363|0867|unused flag
|0xF6F2-4|0364|0868|unused flag
|0xF6F2-5|0365|0869|unused flag
|0xF6F2-6|0366|0870|unused flag
|0xF6F2-7|0367|0871|unused flag
|0xF6F3-0|0368|0872|unused flag
|0xF6F3-1|0369|0873|unused flag
|0xF6F3-2|036A|0874|unused flag
|0xF6F3-3|036B|0875|unused flag
|0xF6F3-4|036C|0876|unused flag
|0xF6F3-5|036D|0877|unused flag
|0xF6F3-6|036E|0878|unused flag
|0xF6F3-7|036F|0879|unused flag
|0xF6F4-0|0370|0880|unused flag
|0xF6F4-1|0371|0881|unused flag
|0xF6F4-2|0372|0882|unused flag
|0xF6F4-3|0373|0883|unused flag
|0xF6F4-4|0374|0884|unused flag
|0xF6F4-5|0375|0885|unused flag
|0xF6F4-6|0376|0886|unused flag
|0xF6F4-7|0377|0887|unused flag
|0xF6F5-0|0378|0888|unused flag
|0xF6F5-1|0379|0889|unused flag
|0xF6F5-2|037A|0890|unused flag
|0xF6F5-3|037B|0891|unused flag
|0xF6F5-4|037C|0892|unused flag
|0xF6F5-5|037D|0893|unused flag
|0xF6F5-6|037E|0894|unused flag
|0xF6F5-7|037F|0895|unused flag
|0xF6F6-0|0380|0896|unused flag
|0xF6F6-1|0381|0897|unused flag
|0xF6F6-2|0382|0898|unused flag
|0xF6F6-3|0383|0899|unused flag
|0xF6F6-4|0384|0900|Bowie has used the Dry Stone to open the way to the Dwarven Village
|0xF6F6-5|0385|0901|Bowie has been pulled by the Jewel of Light towards the Jewel Cave and the entrance to the Jewel Cave has been opened (The flag 999 must be set before in order to trigger this event!; also the stone in front of the chest with the Evil Axe has been moved and this chest has been activated)
|0xF6F6-6|0386|0902|Bowie has pulled the Force Sword out of the tomb in the Jewel Cave
|0xF6F6-7|0387|0903|Creed has offered himself as a priest at the bottom of the Ancient Tower (after Bowie has talked to him; this doesn't set the flag 904)
|0xF6F7-0|0388|0904|Creed has offered himself as a priest at the bottom of the Ancient Tower (after Bowie has tried to pass Creed; this sets also the flag 903)
|0xF6F7-1|0389|0905|unused flag
|0xF6F7-2|038A|0906|unused flag
|0xF6F7-3|038B|0907|unused flag
|0xF6F7-4|038C|0908|unused flag
|0xF6F7-5|038D|0909|unused flag
|0xF6F7-6|038E|0910|The guy at the entrance of Roft has thought that Bowie is a Galam soldier and has tried to run away
|0xF6F7-7|038F|0911|Petro's death scene has played in Roft while Paseran was sitting next to him
|0xF6F8-0|0390|0912|unused flag
|0xF6F8-1|0391|0913|unused flag
|0xF6F8-2|0392|0914|unused flag
|0xF6F8-3|0393|0915|unused flag
|0xF6F8-4|0394|0916|unused flag
|0xF6F8-5|0395|0917|unused flag
|0xF6F8-6|0396|0918|unused flag
|0xF6F8-7|0397|0919|unused flag
|0xF6F9-0|0398|0920|Zeon has given Geshp one last chance to kill Bowie, while Bowie was entering the Galam Drawbridge area
|0xF6F9-1|0399|0921|Zynk has left Bowie at the Galam Drawbridge for Roft, because he was worried about Petro's health (Zynk has to be a follower in order to trigger this event!)
|0xF6F9-2|039A|0922|unused flag
|0xF6F9-3|039B|0923|unused flag
|0xF6F9-4|039C|0924|unused flag
|0xF6F9-5|039D|0925|unused flag
|0xF6F9-6|039E|0926|unused flag
|0xF6F9-7|039F|0927|unused flag
|0xF6FA-0|03A0|0928|unused flag
|0xF6FA-1|03A1|0929|unused flag
|0xF6FA-2|03A2|0930|Bowie has opened the Devil's Head near the Ancient Tower with the Force Sword
|0xF6FA-3|03A3|0931|unused flag
|0xF6FA-4|03A4|0932|unused flag
|0xF6FA-5|03A5|0933|unused flag
|0xF6FA-6|03A6|0934|unused flag
|0xF6FA-7|03A7|0935|unused flag
|0xF6FB-0|03A8|0936|unused flag
|0xF6FB-1|03A9|0937|unused flag
|0xF6FB-2|03AA|0938|unused flag
|0xF6FB-3|03AB|0939|unused flag
|0xF6FB-4|03AC|0940|Bowie has played the piano in Yeel after battle 38 against Geshp and this event has opened the entrance to the basement in Yeel's church
|0xF6FB-5|03AD|0941|Chaz and the priest have went downstairs in Yeel's church
|0xF6FB-6|03AE|0942|Chaz has found nothing about the Holy Sword in his books in underground Yeel
|0xF6FB-7|03AF|0943|unused flag
|0xF6FC-0|03B0|0944|Lemon has jumped off the cliff in Yeel
|0xF6FC-1|03B1|0945|Bowie has recruited Lemon in Yeel
|0xF6FC-2|03B2|0946|unused flag
|0xF6FC-3|03B3|0947|unused flag
|0xF6FC-4|03B4|0948|unused flag
|0xF6FC-5|03B5|0949|unused flag
|0xF6FC-6|03B6|0950|unused flag
|0xF6FC-7|03B7|0951|unused flag
|0xF6FD-0|03B8|0952|unused flag
|0xF6FD-1|03B9|0953|unused flag
|0xF6FD-2|03BA|0954|unused flag
|0xF6FD-3|03BB|0955|unused flag
|0xF6FD-4|03BC|0956|unused flag
|0xF6FD-5|03BD|0957|unused flag
|0xF6FD-6|03BE|0958|unused flag
|0xF6FD-7|03BF|0959|unused flag
|0xF6FE-0|03C0|0960|unused flag
|0xF6FE-1|03C1|0961|unused flag
|0xF6FE-2|03C2|0962|unused flag
|0xF6FE-3|03C3|0963|unused flag
|0xF6FE-4|03C4|0964|unused flag
|0xF6FE-5|03C5|0965|unused flag
|0xF6FE-6|03C6|0966|unused flag
|0xF6FE-7|03C7|0967|unused flag
|0xF6FF-0|03C8|0968|unused flag
|0xF6FF-1|03C9|0969|unused flag
|0xF6FF-2|03CA|0970|unused flag
|0xF6FF-3|03CB|0971|unused flag
|0xF6FF-4|03CC|0972|unused flag
|0xF6FF-5|03CD|0973|unused flag
|0xF6FF-6|03CE|0974|unused flag
|0xF6FF-7|03CF|0975|unused flag
|0xF700-0|03D0|0976|unused flag
|0xF700-1|03D1|0977|unused flag
|0xF700-2|03D2|0978|unused flag
|0xF700-3|03D3|0979|unused flag
|0xF700-4|03D4|0980|unused flag
|0xF700-5|03D5|0981|Two years after beating Zeon Bowie has agreed to go with his friends and Sir Astral to Granseal Castle
|0xF700-6|03D6|0982|The princess has recovered from poison and it was decided in Granseal Castle that Bowie has to kiss her awake
|0xF700-7|03D7|0983|Granseal's Minister has expressed his respect for Bowie's heroic deeds and has wished for him to rule the kingdom with the Princess
|0xF701-0|03D8|0984|Granseal's Minister has asked Bowie to kiss Princess Elis
|0xF701-1|03D9|0985|unused flag
|0xF701-2|03DA|0986|unused flag
|0xF701-3|03DB|0987|unused flag
|0xF701-4|03DC|0988|unused flag
|0xF701-5|03DD|0989|unused flag
|0xF701-6|03DE|0990|unused flag
|0xF701-7|03DF|0991|unused flag
|0xF702-0|03E0|0992|unused flag
|0xF702-1|03E1|0993|unused flag
|0xF702-2|03E2|0994|unused flag
|0xF702-3|03E3|0995|unused flag
|0xF702-4|03E4|0996|unused flag
|0xF702-5|03E5|0997|unused flag
|0xF702-6|03E6|0998|unused flag
|0xF702-7|03E7|0999|The Nazca ship has been shot down and it has crash landed on Grans Island (also the Ancient Hall's door to the magic tunnel has been opened; also the cutscene has been unlocked, where Bowie is pulled by the Jewel of Light towards the Jewel Cave and the entrance to the Jewel Cave opens; also the map Ancient Tower underground room 2 has switched to map Zeon arena; also an entrance to the final battle map has been opened from the left side and the old access from the right side has been made impassable; also the portcullis in Galam has been opened)
|.|.|.|.
|0xF703-0..0xF705-7|3E8..3FF|1000..1023|unused flags
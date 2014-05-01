### RAM Map



|Address |Description |
|:-------|:-----------|
|FF0000              |battle scene text message #s with arguments, all word length, stack
|FF3000              |pixel data for tileset 1
|FF4400              |obstruction data for current moving character (terrain values for all movable tiles (including targetting))
|FF4D00              |obstruction data for current moving character (boolean values for all movable tiles (including targetting))
|FF5600              |possible targets on each map tile during battle (FF if no target) (during targetting only)
|FF5F00              |obstruction data for battle map (terrain)
|FF6802              |pixel data for textbox
|FF9803              |whether or not current enemy is currently moving (00 or FF)
|FF9804              |move order for enemy (00-03, one tile per byte, until FF is found)
|FFA804-FFA80B       |camera pos, and layer pos/parallax?
|FFA810              |camera X relative to 0 ???
|FFA812              |camera Y relative to 0 ???
|FFA814              |camera X relative to map bounds ???
|FFA816              |camera Y relative to map bounds ???
|FFA818              |camera X dest relative to 0 ???
|FFA81A              |camera Y dest relative to 0 ???
|FFA81C              |camera X dest relative to map bounds ???
|FFA81E              |camera Y dest relative to map bounds ???
|FFA82C              |seems to hold who the current player entity is, or if player has control at all, or something like this
|FFA82D              |goes to 1 very quickly when entering a house (layer disappearing?)
|FFA82E-FFA849       |map properties, loaded on map load
|FFA84A              |current event type and args
|FFA86A              |address of tile animations for current map, or FFFFFFFF if none
|FFA86E              |seemingly always 1, loaded during map properties load ???
|FFA876              |address of end of window tile information
|FFA87e              |current windows information list; entries are 16 bytes (address of tiles, width, height, x, y, from/to animation coords?)
|FFA902              |start of entity information
|FFAF02              |tile cursor entity information
|FFAF42              |holds which roof hide script we're doing (so we know which to undo); 0 when none
|FFAF44              |??? (18 or 10 or 15)
|FFAF46              |a byte from map properties ???
|FFAF70              |Huffman barrel
|FFAF72              |Huffman length
|FFAF74              |decoded symbol
|FFAF7A              |list of items/spells for diamond-menu
|FFAF90              |battle: tile position of currently moving (x, y)
|FFAFA0              |64 1-byte slots for entities ???
|FFAFE7              |current diamenu choice (0-3)
|FFAFFE              |holds number of tiles to change for eye animation
|FFB000              |start of eye animation data (x pos, y pos, new tile index (2 bytes))
|FFB03C              |holds counter for portrait blink (blinks when 0 and resets)
|FFB03E              |holds number of tiles to change for mouth animation
|FFB040              |start of mouth animation data (x pos, y pos, new tile index (2 bytes))
|FFB07C              |counter of some sort relating to portrait only ???
|FFB07E              |offset ???
|FFB080              |state of portrait window (0-3: static, blink+mouth, blink, mouth?)
|FFB081              |textbox type, or whether there's a portrait?
|FFB083              |flag for whether or not we're done with typewritering
|FFB084              |state of mouth (0-1)
|FFB096              |width of current window in tiles???
|FFB09C              |which sound to use for speech blips
|FFB09E              |highest sound ???
|FFB0A0              |currently used portrait
|FFB0A8              |seems to control whether to transition windows???
|FFB0A9              |debug mode is set (FF000000)
|FFB0AD              |current map's music index ???
|FFB0AE              |list of indexes, relative to whatever we're doing (items in shop, members in force (all/join/purge), etc)
|FFB12e              |number of entries in the index list (starting at RAM:b0ae)
|FFB130              |current page of items (shop or caravan)
|FFB132              |current item on page (relative)
|FFB134              |number of items on page
|FFB136              |current selection in member screen (absolute, refers to first entry)
|FFB138              |current selection in member screen (relative)
|FFB13f              |textbox state ??? (1 normally, 2 when animating in or out, 3 when displayed)
|FFB140              |1-byte slots containing the entity number of every PC
|FFB160              |1-byte slots containing the entity number of loaded NPCs
|FFB18A              |currently moving battle entity
|FFB18c              |currently moving battle entity's action (spell or item idx)
|FFB19A              |whether or not camera has to move (00 or FF)
|FFB1AC              |stores enemy targetting AI command for each monster
|FFB1DC              |stores movement AI command for each monster
|FFB3CC              |frame counter for battle scene
|FFB3CE              |entity # of current monster in battle scene
|FFB3D0              |battle sprite # of current monster in battle scene
|FFB3D2              |battle sprite palette # of current monster in battle scene
|FFB3D4              |entity # of current character in battle scene
|FFB3D6              |battle sprite # of current character in battle scene
|FFB3D8              |battle sprite palette # of current character in battle scene
|FFB3DA              |battle sprite # of current character's equipped weapon in battle scene
|FFB3DC              |battle sprite palette # of current character's equipped weapon in battle scene
|FFB3DE              |enemy battle sprite animation speed
|FFB3E0              |enemy battle sprite animation speed counter
|FFB3E2              |ally battle sprite animation speed
|FFB3E4              |ally battle sprite animation speed counter
|FFB3E8              |class of current acting unit (during battle scene)
|FFb402              |number of dead members ???
|FFb406              |variables for current spell animation code
|FFb56a              |potency of screen shake ???
|FFb56d              |bitflags for battle sprite (1 = enemy battle sprite change frames)
|FFb57a              |mystery word from battle sprite data ???
|FFB582              |which battle background we're currently using
|FFb584              |something to do with spell animation (current frame idx) ???
|FFb58a              |list of dead members ???
|FFb62a              |gold gained from skirmish ???
|FFB62C              |amount of experience gained from action
|FFB62E              |current action type
|FFB630              |selected item/spell number for use
|FFB632              |unit index targetted by item
|FFB634              |selected item slot to use (00 through 03)
|FFB638              |current spell idx in battle, for name/effect
|FFB63A              |current spell level in battle, for name/effect
|FFb63c              |current item idx in battle, for name/effect
|FFB63E              |number of targets reachable by current action from current position
|FFB640              |number of party members in battle party (1 to 12)
|FFB642              |number of party members not in battle party
|FFB646              |holds current script number
|FFB648|
|FFB64A              |index of first ally in skirmish (FF if none)
|FFb64b              |index of last ally in skirmish (FF if none)
|FFB64C              |index of first enemy in skirmish (FF if none)
|FFb64d              |index of last enemy in skirmish (FF if none)
|FFB64E              |index of current attacker in battle
|FFB652              |indexes of currently available targets in battle / chosen targets during skirmish
|FFB682              |indexes of party members currently in battle party
|FFB68E              |indexes of party members currently not in battle party
|FFB6C2              |terrain cost list for current unit, straight from ROM
|FFB6D2              |current shop index
|FFB6D4              |variable containing x position of text, for wrapping
|FFB6D5              |variable containing y position of text (in lines)
|FFB6D6              |palette index for text color (01 of palette 3)
|FFB6D7              |length of current Huffman string (bytes)
|FFB6E8              |previous unit to move in battle (or current unit idx for whatever we're doing???)
|FFB6F0              |contains ASCII string for names; terminated with 00
|FFB776              |contains current number loaded for printing
|FFB77E              |address of current Huffman-encoded script byte
|FFB800- FFB8A0     |portrait art data in memory, references to tiles
|FFB8A0- FFBA80     |textbox art data in memory, references to tiles
|FFD000              |palette 1 (2 bytes each color, ?BGR)
|FFD020              |palette 2 (2 bytes each color, ?BGR)
|FFD040              |palette 3 (2 bytes each color, ?BGR)
|FFD060              |palette 4 (2 bytes each color, ?BGR)
|FFDC80              |start of entity info ???
|FFDE80              |loaded number
|FFDE97              |player 1 state of buttons (80=start, 40=A, 20=C, 10=B, 8=right, 4=left, 2=down, 1=up)
|FFDE98              |player 1 state of buttons (80=start, 40=A, 20=C, 10=B, 8=mode, 4=X, 2=Y, 1=Z)
|FFDE9a              |player 2 state of buttons (80=start, 40=A, 20=C, 10=B, 8=right, 4=left, 2=down, 1=up)
|FFDE9b              |player 2 state of buttons (80=start, 40=A, 20=C, 10=B, 8=mode, 4=X, 2=Y, 1=Z)
|FFDE9C              |first direction moved (same as above) if still moving (or holding move buttons)
|FFDEA4              |value for "randomizing"
|FFDEE0              |number of songs in stack
|FFDEE1              |current song playing
|FFDEE2              |previous songs
|FFdef7|
|FFdef8              |what kind of action we're currently doing
|FFdef9              |ticks of current second; increments RAM:df20 when hits 0x40
|FFdefa              |pointers to common functions  ???
|FFDF20              |game playtime
|FFDF4a              |current portrait palette ???
|FFDFB0              |"random" value for determining AI/hit chance??
|FFE800              |start of character data
|FFEF00              |start of loaded monster data
|FFF600              |gold (4 bytes)
|fff604              |deals section contents (4 bits per item idx, number of that item idx in deals so up to 15 (f))
|FFF644              |number of items in caravan
|FFF646              |idxes of items in caravan (1 byte each, 7f for no item, 64 items)
|FFF686              |flags
|FFF706              |camera lock x1
|FFF707              |camera lock y1
|FFF708              |camera lock x2
|FFF709              |camera lock y2
|FFF710              |holds which player entity we are (00=BOWIE, 01=caravan, 02=raft)
|FFF711              |holds which map index we're currently using
|FFF712              |holds which battle we're currently doing
|FFF719              |holds which church we last saved at (for teleporting back after we EGRESS or lose)
|FFF71A              |current turn order 2 byte pairs (index, altered agility score)
|FFF79A              |current turn index * 2 (or current byte of F71A)
|FFF7A8              |current mithril weapon index (may be after too, for multiple)
|FFFF38              |holds which script line index we're currently using
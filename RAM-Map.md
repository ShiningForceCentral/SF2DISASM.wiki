### RAM Map



|Address |Description |
|:-------|:-----------|
|0xFF0000-             |battle scene text message #s with arguments, all word length, stack, pixel data for tileset 3
|0xFF1000-             |pixel data for tileset 1
|0xFF2000-             |pixel data for tileset 4
|0xFF3000-             |pixel data for tileset 5, battle backgrounds
|0xFF4400-             |obstruction data for current moving character (terrain values for all movable tiles (including targetting))
|0xFF4D00-             |obstruction data for current moving character (boolean values for all movable tiles (including targetting))
|0xFF5600-             |possible targets on each map tile during battle (FF if no target) (during targetting only)
|0xFF5F00-0xFF5FFF     |obstruction data for battle map (terrain)
|0xFF6000-0xFF67FF     |
|0xFF6802              |pixel data for textbox, pixel data for tileset 2?
|0xFF8806-             |number of targets reachable by spell action
|0xFF8808-             |number of targets reachable by item action
|0xFF880E-0xFF883D     |targets reachable by attack action
|0xFF883E-0xFF886D     |targets reachable by spell action
|0xFF886E-0xFF889D     |targets reachable by item action
|0xFF889E-0xFF88CD     |movement to attack action targets
|0xFF88CE-0xFF88FD     |movement to spell action targets
|0xFF88FE-0xFF892E     |movement to item action targets
|0xFF892E-0xFF895D     |priority of attack action targets
|0xFF895E-0xFF898D     |priority of spell action targets
|0xFF898E-0xFF89BD     |priority of item action targets
|0xFF9004-             |spell icon graphics (when in a status screen)
|0xFF9304-             |item icons (plus jewels of light / evil) in status screen
|0xFF9803              |whether or not current enemy is currently moving (00 or FF)
|0xFF9804-             |battle entity move string (00-03, direction byte, until FF is found)
|0xFF9B04-0xFFA303     |animating tiles used on current map
|0xFFA304-0xFFA703     |some other kind of map tiles... possibly also animated?
|0xFFA804-0xFFA807     |viewplane A/B x-axis counters
|0xFFA808-0xFFA80B     |viewplane A/B y-axis counters
|0xFFA80C-0xFFA80D     |screen shake intensity
|0xFFA80E-0xFFA80F     |
|0xFFA810-0xFFA811     |viewplane A x-axis current offset
|0xFFA812-0xFFA813     |viewplane A y-axis current offset
|0xFFA814-0xFFA815     |viewplane B x-axis current offset
|0xFFA816-0xFFA817     |viewplane B y-axis current offset
|0xFFA818-0xFFA819     |viewplane A x-axis destination offset
|0xFFA81A-0xFFA81B     |viewplane A y-axis destination offset
|0xFFA81C-0xFFA81D     |viewplane B x-axis destination offset
|0xFFA81E-0xFFA81F     |viewplane B y-axis destination offset
|0xFFA820-0xFFA821     |viewplane A x-axis scroll speed
|0xFFA822-0xFFA823     |viewplane A y-axis scroll speed
|0xFFA824-0xFFA825     |viewplane B x-axis scroll speed
|0xFFA826-0xFFA827     |viewplane B y-axis scroll speed
|0xFFA828-0xFFA829     |
|0xFFA82A              |
|0xFFA82B              |[Unused]
|0xFFA82C              |target entity of camera
|0xFFA82D              |viewplane update bitmap; goes to 1 very quickly when entering a house (layer disappearing?)... used in csc34_setBlocks
|0xFFA82E-0xFFA849     |map properties, loaded on map load
|0xFFA84A-0xFFA84F     |current event type and args
|0xFFA84C              |related to how map transitions (eg scroll left/right/up/down)
|0xFFA84D              |new map ID when warping to new map
|0xFFA84E              |starting X position when warping to new map
|0xFFA84F              |starting Y position when warping to new map
|0xFFA850              |starting facing when warping to new map
|0xFFA851-0xFFA869     |[Unused]
|0xFFA86A-0xFFA86D     |address of tile animations for current map, or FFFFFFFF if none
|0xFFA86E-0xFFA86F     |counter for map animation
|0xFFA870              |map to animate
|0xFFA876-             |address of end of window tile information
|0xFFA87E-0xFFA8FD     |current windows information list; entries are 16 bytes (address of tiles, width, height, x, y, from/to animation coords?)
|0xFFA900              |
|0xFFA901              |[Unused]
|0xFFA902-0xFFAF21     |entity information
|0xFFAF02-0xFFAF21     |tile cursor entity information
|0xFFAF22-             |controlled entity and followers
|0xFFAF42-0xFFAF43     |holds which roof hide script we're doing (so we know which to undo); 0 when none
|0xFFAF44-0xFFAF45     |sprite size
|0xFFAF46              |map area layer type
|0xFFAF47-0xFFAF66     |[Unused] (byte for each ally in unused subroutine)
|0xFFAF70              |Huffman barrel
|0xFFAF72              |Huffman length
|0xFFAF74              |decoded symbol
|0xFFAF7A              |list of items/spells for diamond-menu
|0xFFAF7A              |area of effect for spells and whatnot (word)
|0xFFAF90              |battle: tile position of currently moving (x, y)
|0xFFAFA0              |64 1-byte slots for entities ???
|0xFFAFE7              |current diamenu choice (0-3)
|0xFFAFFE              |holds number of tiles to change for eye animation
|0xFFB000              |start of eye animation data (x pos, y pos, new tile index (2 bytes))
|0xFFB03C              |holds counter for portrait blink (blinks when 0 and resets)
|0xFFB03E              |holds number of tiles to change for mouth animation
|0xFFB040              |start of mouth animation data (x pos, y pos, new tile index (2 bytes))
|0xFFB07C              |counter of some sort relating to portrait only ???
|0xFFB07E              |offset ???
|0xFFB080              |state of portrait window (0-3: static, blink+mouth, blink, mouth?)
|0xFFB081              |textbox type, or whether there's a portrait?
|0xFFB083              |flag for whether or not we're done with typewritering
|0xFFB084              |state of mouth (0-1)
|0xFFB096              |width of current window in tiles???
|0xFFB096              |walking sound ($4F normally, $63 if Chirrup, $00 outside battle)
|0xFFB09C              |which sound to use for speech blips
|0xFFB09E              |highest sound ???
|0xFFB0A0              |currently used portrait
|0xFFB0A8              |special turbo; $00 (not set) or $FF (set)
|0xFFB0A9              |debug mode code; $00 (not entered) or $FF (entered)
|0xFFB0AA              |control opponent; $00 (not set) or $FF (set)
|0xFFB0AB              |auto battle; $00 (not set) or $FF (set)
|0xFFB0AC              |cheat mode config code; $00 (not entered) or $FF (entered)
|0xFFB0AD              |map properties - music to play
|0xFFB0AE-0xFFB0ED     |list of indexes, relative to whatever we're doing (items in shop, members in force (all/join/purge), etc)
|0xFFB12E              |number of entries in the index list (starting at RAM:b0ae)
|0xFFB130              |current page of items (shop or caravan)
|0xFFB132              |current item on page (relative)
|0xFFB134              |number of items on page
|0xFFB136              |current selection in member screen (absolute, refers to first entry)
|0xFFB138              |current selection in member screen (relative)
|0xFFB13F              |textbox state ??? (1 normally, 2 when animating in or out, 3 when displayed)
|0xFFB140              |1-byte slots containing the entity number of every PC
|0xFFB160              |1-byte slots containing the entity number of loaded NPCs
|0xFFB188              |music play in battle; 02=unpro, 03=promo, 05=enemy, 06=boss, 07=zeon
|0xFFB18A              |currently moving battle entity
|0xFFB18C              |currently moving battle entity's action (spell or item idx)
|0xFFB19A              |whether or not camera has to move (00 or FF)
|0xFFB1AC              |stores enemy targetting AI command for each monster
|0xFFB1DC              |stores movement AI command for each monster
|0xFFB3CC              |frame counter for battle scene
|0xFFB3CE              |entity # of current monster in battle scene
|0xFFB3D0              |battle sprite # of current monster in battle scene
|0xFFB3D2              |battle sprite palette # of current monster in battle scene
|0xFFB3D4              |entity # of current character in battle scene
|0xFFB3D6              |battle sprite # of current character in battle scene
|0xFFB3D8              |battle sprite palette # of current character in battle scene
|0xFFB3DA              |battle sprite # of current character's equipped weapon in battle scene
|0xFFB3DC              |battle sprite palette # of current character's equipped weapon in battle scene
|0xFFB3DE              |enemy battle sprite animation speed
|0xFFB3E0              |enemy battle sprite animation speed counter
|0xFFB3E2              |ally battle sprite animation speed
|0xFFB3E4              |ally battle sprite animation speed counter
|0xFFB3E8              |class of current acting unit (during battle scene)
|0xFFB402              |number of dead members ???
|0xFFB406              |variables for current spell animation code
|0xFFB56A              |potency of screen shake ???
|0xFFB56D              |bitflags for battle sprite (1 = enemy battle sprite change frames)
|0xFFB57A              |mystery word from battle sprite data ???
|0xFFB582              |which battle background we're currently using
|0xFFB584              |something to do with spell animation (current frame idx) ???
|0xFFB58A              |list of dead members ???
|0xFFB62A              |gold gained from previous battle action (2 bytes)
|0xFFB62C              |experience gained from previous battle action (2 bytes)
|0xFFB62E              |current battle action type; 00=attack, 01=magic, 02=item, 03=stay, 04=explode, 05=muddle, 06=laser
|0xFFB630              |selected item/spell number for use
|0xFFB632              |unit index targeted by item
|0xFFB634              |selected item slot to use (00 through 03)
|0xFFB636              |related to double/counter .... 00 = normal attack, 01 = double attack, 02 = counter attack
|0xFFB638              |current spell idx in battle, for name/effect
|0xFFB63A              |current spell level in battle, for name/effect
|0xFFB63C              |current item idx in battle, for name/effect
|0xFFB63E              |number of targets reachable by current action from current position
|0xFFB640              |number of current battle party members (1 to 12)
|0xFFB642              |number of current reserve members (0 to 29)
|0xFFB646              |holds current script number
|0xFFB648|
|0xFFB64A              |index of first ally in current battle (FF if none)
|0xFFB64B              |index of last ally in current battle (FF if none)
|0xFFB64C              |index of first enemy in current battle  (FF if none)
|0xFFB64D              |index of last enemy in current battle (FF if none)
|0xFFB64E              |index of current attacker in battle
|0xFFB652              |indexes of currently available targets in battle / chosen targets during skirmish
|0xFFB682              |indexes of current battle party members (12 slots, 1 byte each)
|0xFFB68E              |indexes of current reserve members
|0xFFB6C2              |terrain cost list for current unit, straight from ROM
|0xFFB6D2              |current shop index
|0xFFB6D4              |variable containing x position of text, for wrapping
|0xFFB6D5              |variable containing y position of text (in lines)
|0xFFB6D6              |palette index for text color (01 of palette 3)
|0xFFB6D7              |length of current Huffman string (bytes)
|0xFFB6E8              |previous unit to move in battle (or current unit idx for whatever we're doing???)
|0xFFB6F0              |contains ASCII string for names; terminated with 00
|0xFFB776              |contains current number loaded for printing
|0xFFB77E              |address of current Huffman-encoded script byte
|0xFFB800-0xFFB8A0     |portrait art data in memory, references to tiles
|0xFFB8A0-0xFFBA80     |textbox art data in memory, references to tiles
|0xFFD000              |palette 1 (2 bytes each color, ?BGR)
|0xFFD020              |palette 2 (2 bytes each color, ?BGR)
|0xFFD040              |palette 3 (2 bytes each color, ?BGR)
|0xFFD060              |palette 4 (2 bytes each color, ?BGR)
|0xFFD080-0xFFD09F     |palette for battle sprites, palette for current map
|0xFFD0C0-0xFFD0DF     |palette for U/I sprites
|0xFFDC80-0xFFDCFF     |start of entity info / sprite table? 16 entries of 8 bytes
|0xFFDD00-0xFFDDFF     |sprite table... for force members? 32 entries of 8 bytes
|0xFFDE00-0xFFDE7F     |sprite table? 16 entries of 8 bytes
|0xFFDE80              |loaded number
|0xFFDE97              |player 1 button group A (80=Start, 40=A, 20=C, 10=B, 8=Right, 4=Left, 2=Down, 1=Up)
|0xFFDE98              |player 1 button group B (80=Start, 40=A, 20=C, 10=B, 8=Mode, 4=X, 2=Y, 1=Z)
|0xFFDE99              |player 2 button group A (80=Start, 40=A, 20=C, 10=B, 8=Right, 4=Left, 2=Down, 1=Up)
|0xFFDE9A              |player 2 button group B (80=Start, 40=A, 20=C, 10=B, 8=Mode, 4=X, 2=Y, 1=Z)
|0xFFDE9B              |current player (= player 1 button group A by default) 
|0xFFDE9C              |first direction moved (same as above) if still moving (or holding move buttons)
|0xFFDEA4              |value for "randomizing"
|0xFFDEE0              |number of songs in stack
|0xFFDEE1              |current song playing
|0xFFDEE2              |previous songs
|0xFFDEF0-0xFFDEF5     |related to various screen effects (fade, flash, tint) and their speed
|0xFFDEF7              |
|0xFFDEF8              |what kind of action we're currently doing
|0xFFDEF9              |frames of current second in battle; increments 0xFFDF1E when hits 60
|0xFFDEFA              |pointers to common functions  ???
|0xFFDF1E-0xFFDF21     |current battle time (in seconds; 1 sec = 60 frames)
|0xFFDF22-0xFFDF25     |special battle time (in seconds)
|0xFFDF4A              |current portrait palette ???
|0xFFDFB0              |"random" value for determining AI/hit chance??
|0xFFE800-0xFFEEFF     |character data (32 character slots, 56 bytes each)
|0xFFEF00-0xFFF5FF     |monster data loaded from current battle (32 monster slots, 56 bytes each)
|0xFFF600              |current force gold (4 bytes)
|0xFFF604-0xFFF643     |items in deals (128 slots, 4 bits each, item index is location, number of that item index is entry (up to 15 (=F))
|0xFFF644              |number of items in caravan
|0xFFF646-0xFFF685     |item indexes in caravan (64 slots, 1 byte each, 7F=no item)
|0xFFF686-0xFFF705     |game flags (1024 slots, 1 bit each, set=1, not set=0)
|0xFFF706              |camera lock x1
|0xFFF707              |camera lock y1
|0xFFF708              |camera lock x2
|0xFFF709              |camera lock y2
|0xFFF710              |current player type (00=Bowie, 01=caravan, 02=raft)
|0xFFF711              |current map
|0xFFF712              |current battle
|0xFFF713              |raft x coord
|0xFFF714              |raft y coord
|0xFFF715              |raft facing
|0xFFF717              |battle message speed (00=slow, 01=medium slow, 02=medium fast, 03=fast)
|0xFFF718              |battle messages toggle (00=on, 01=off)
|0xFFF719              |holds which church we last saved at (for teleporting back after we EGRESS or lose)
|0xFFF71A              |current turn order 2 byte pairs (index, altered agility score)
|0xFFF79A              |current turn index * 2 (or current byte of F71A)
|0xFFF79C              |saved battle time (mid battle; in seconds)
|0xFFF7A0              |special battle record (359999 seconds = 99 hours 59 min 59 sec at the game start)
|0xFFF7A4-0xFFF7A7     |enemy item dropped flags (32 slots, 1 bit each, set=1, not set=0)
|0xFFF7A8-0xFFF7AF     |currently ordered mithril weapons at the blacksmith (4 slots, 2 bytes each)
|0xFFFF38              |holds which script line index we're currently using
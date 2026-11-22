# Sources

Where the numbers of these pages come from. The pages are written by the script `tools/wiki_rules.py` of ASCENT from the files of an installed Descent to Undermountain 1.3. Addresses are linear addresses in `DTUGAME.EXE` 1.3 (object 1 at 0x10000). The reverse engineering notes are in `docs/re/` of the ASCENT repository.

## Kinds of numbers

| Kind | Source |
|---|---|
| Item and spell names, damage dice, to-hit and damage bonuses, values, class flags, spell levels, radii | the item and spell lines (`$WEAPON`, `$ARMOR`, `$OBJECT`, `$SPELL`) of the table `YPINN.BIN` |
| Race, class, ability, experience, THAC0, hit point, saving throw, slot, thief and turn undead tables; armor class of the items | data tables of `DTUGAME.EXE` (below) |
| Spell effects, durations, saves, item effects, potion effects | the code of `DTUGAME.EXE`: the spell cases of 0x8CFFF (jump table 0x8CF1F), the item use 0x37A6A, the worn item bits 0xAFB55 |

## Units

- Two game units are one foot: the fall message of the game divides the fall distance by two (`fell >> 17`).
- Game seconds: the game messages call 60 of them a minute and 3600 an hour.
- Spell missiles fly 100 units (50 ft) per second: no `$SPELL` line has `speed=`, and the default of the reader 0x242F6 is 100.0. They live 30 s, Lightning Bolt 2 s and Melf's Acid Arrows (L/3 + 1) minutes (0x56FF6 writes the life of the missile template).

## The tables of all levels

The item and spell lines of the level tables were compared with `YPINN.BIN`: names, dice, bonuses, values, classes, spell levels, ranges, radii, durations, types and the rule flags. 31 tables are levels of the mission list `DTU.MSN`; all of them agree. The mission levels `madlands`, `playgrnd` have no table of their own in the unpacked files.

The tables `BASE.BIN`, `BAT1.BIN`, `CLAN.BIN`, `CLAN4.BIN`, `DEMO.BIN`, `DROW.BIN`, `MINES1.BIN`, `MOIN1.BIN`, `MULHOR.BIN`, `NETHER.BIN`, `PORTAL.BIN`, `PRISON1.BIN`, `SPIDER.BIN`, `THIEF.BIN`, `TRAIN1.BIN` are not levels of the mission. Of these, `BASE.BIN`, `DEMO.BIN`, `MINES1.BIN`, `MOIN1.BIN`, `PRISON1.BIN`, `SPIDER.BIN`, `TRAIN1.BIN` differ from `YPINN.BIN` (older dialects of the table, docs/formats/tbl.md); the pages do not use them.

## Data tables of the executable

| Address | Count | Contents |
|---|---|---|
| 0x13FECE | 6 | allowed classes by race (bit masks, tested at 0x88B25) |
| 0x13FCFF | 36 | racial ability adjustments, 6 rows of STR DEX CON INT WIS CHA (pointers at 0x13FD8F) |
| 0x13FB03 | 72 | racial ability limits, 6 rows of 6 minimums and 6 maximums (pointers at 0x13FCE3) |
| 0x13A956 | 20 | strength to-hit bonus (read by 0x2A789) |
| 0x13A9A2 | 20 | strength damage bonus (0x2B494) |
| 0x13A9F2 | 5 | exceptional strength to-hit, 18/01-50 to 18/00 (0x2A7B9) |
| 0x13AA06 | 5 | exceptional strength damage |
| 0x14019A | 20 | dexterity armor class adjustment (0xAFB55) |
| 0x1402E2 | 20 | constitution hit points per level, not a fighter |
| 0x140332 | 20 | constitution hit points per level, fighter |
| 0x14023E | 20 | intelligence column of the statistics screen (no rule reads it) |
| 0x1403D2 | 80 | cleric bonus slots by wisdom, 4 rows for spell levels 1 to 4 (0x3575B) |
| 0x13F2DD | 20 | market: percent of the value that the player gets (0x86F75) |
| 0x13F32D | 20 | market: percent of the value that the player pays |
| 0x1461C8 | 30 | thief skills by race, 5 rows (0x8BDE5) |
| 0x146078 | 84 | thief skills by dexterity, 4 rows of 21 |
| 0x1466E8 | 6 | racial search for secret doors, d6 (0xB3ECE) |
| 0x145FA0 | 21 | experience, cleric (0xAF43A) |
| 0x145F4C | 21 | experience, mage |
| 0x145EF8 | 21 | experience, fighter |
| 0x145FF4 | 21 | experience, thief |
| 0x146548 | 18 | THAC0, cleric (read at level + 1 by 0xAF605) |
| 0x14657E | 18 | THAC0, mage |
| 0x14656C | 18 | THAC0, fighter |
| 0x14655A | 18 | THAC0, thief |
| 0x146518 | 4 | hit die by class (0xAF694) |
| 0x146298 | 20 | hit dice by level, cleric |
| 0x1462E8 | 20 | hit dice by level, mage |
| 0x146338 | 20 | hit dice by level, fighter |
| 0x146388 | 20 | hit dice by level, thief |
| 0x1463D8 | 20 | fixed hit points by level, cleric |
| 0x146428 | 20 | fixed hit points by level, mage |
| 0x146478 | 20 | fixed hit points by level, fighter |
| 0x1464C8 | 20 | fixed hit points by level, thief |
| 0x145642 | 20 | saving throws, cleric (0xAE596) |
| 0x145656 | 15 | saving throws, thief |
| 0x145665 | 30 | saving throws, fighter |
| 0x145683 | 15 | saving throws, mage |
| 0x1456E2 | 4 | levels per row of the saving throw tables |
| 0x145CD8 | 162 | mage spell slots, 18 rows of 9 (0x3575B) |
| 0x145DF8 | 126 | cleric spell slots, 18 rows of 7 |
| 0x145C04 | 53 | armor class of the armor lines by number (0xAFBDA) |
| 0x145A04 | 128 | armor class of the misc lines by number |
| 0x1458B8 | 83 | armor class of the weapon lines by number |
| 0x146240 | 20 | Gloves of Dexterity, by dexterity |
| 0x2FACC | 19 | Potion of Toughening: system shock by constitution 1 to 19 |
| 0x2FA94 | 14 | spells of the Spider Piece (misc 20) |
| 0x13A8DB | 56 | cast time of each spell in game seconds; the table fixup 0x1A344 writes it over cast_time= of the $SPELL lines |
| 0xA6487 | 126 | turn undead: 9 rows of 14 (0xADC46) |

## Spell code

L is the caster level: 0x91EC1 returns the level of the class of the spell. For a mage spell it takes the first class that is not a cleric, so a fighter or a thief casts a mage wand at the own class level. The damage function is 0x91BC3 (each die `rand() % sides + 1`, then the per level part), the area function 0x90CEF, the save function 0xAE596 (category 4 for spells).

| Spell | Line | Code | Detail |
|---|---|---|---|
| Abjure | 0 | 0x8D297 |  |
| Aid | 1 | 0x8D3F7 |  |
| Armor | 2 | 0x8D4E7, 0xB05D9 |  |
| Bless | 3 | 0x8D58E, 0x2AD27 |  |
| Burning Hands | 4 | 0x8D614, 0x911AA |  |
| Chill Touch | 5 | 0x8D62F, 0x29E3D | The case acts only when the target is the caster (0x8D633); the line is not self-cast, so the missile never hits the caster. The cold dice of the line are never rolled. |
| Color Spray | 6 | 0x8D6D4 |  |
| Confusion | 7 | 0x8DB82 |  |
| Continual Light (Cleric) | 8 | 0x8DC1D, 0x90CEF |  |
| Continual Light (Mage) | 9 | 0x8DC1D, 0x90CEF |  |
| Cure Light Wounds | 10 | 0x8DE4B |  |
| Cure Serious Wounds | 11 | 0x8DF37 |  |
| Detect Magic | 12 | 0x8E019 | Sets effect bit 6. The renderer reads it (0x670DB, 0x75726). |
| Dispel Magic | 13 | 0x8E0B5, 0x56D36 | The line has cast_in_front, which sets the self-cast bit (+0x37 bit 0, 0x253C7), so 0x56A0D casts it on the player. |
| Fear | 14 | 0x8E2D8, 0x13407, 0x903D4 |  |
| Feather Fall | 15 | 0x8E464, 0x9DEDD |  |
| Fireball | 16 | 0x8E55C, 0x91BC3 | The case sets #fire_damage_dice = min(L, 10); the sides are 0 (fire_damage_dice=0 in every table). Each 0-sided die adds 0 (see the divide error handler), so the damage is fire_damage_level x L = 6L. Type TARGET: only the creature hit. |
| Flaming Sphere | 17 | 0x8E5B1 |  |
| Flame Walk | 18 | 0x8E5D1 |  |
| Fly | 19 | 0x8E665 |  |
| Free Action | 20 | 0x8E6F2 |  |
| Haste | 21 | 0x8E79C, 0x9DE13, 0x41EC3 |  |
| Hold Person | 22 | 0x8E85A |  |
| Hold Undead | 23 | 0x8EA21 |  |
| Improved Invisibility | 24 | 0x8EB53 |  |
| Infravision | 25 | 0x8EBE8 |  |
| Invisibility | 26 | 0x8ECB4 |  |
| Jump | 27 | 0x8ED20, 0x9EA62 |  |
| Knock | 28 | 0x8FFE5, 0x26C2F | The case of 0x8CFFF has no code; the door code is in the wall hit 0x26C2F (0x7E859), which a self-cast spell never reaches. |
| Levitate | 29 | 0x8EDB2, 0x9DEAE |  |
| Light (Mage) | 30 | 0x8DC1D, 0x90CEF |  |
| Light (Cleric) | 31 | 0x8DC1D, 0x90CEF |  |
| Lightning Bolt | 32 | 0x8EE76, 0x91BC3 | As Fireball: #elec_damage_dice = min(L, 10) dice of 0 sides add 0; elec_damage_level 6. The missile lives 2 s. |
| Magic Missile | 33 | 0x8EED5, 0x56FF6 | damage_bonus=1 of the line is not added (0x91BC3 does not read it). |
| Magical Stone | 34 | 0x8EEFE |  |
| Magical Vestment | 35 | 0x8EF49, 0xB0606 |  |
| Melf's Acid Arrows | 36 | 0x8EFE0, 0x56FF6 | Dtu_fix_melf_acid (dtuspell.c melf_acid_hit, acid_frame). 1.3: #acid_damage_dice = 2 (L/3) + 2 dice of 0 sides (no acid_damage_dice key in any table) add 0; acid_damage_level 4. The missile lives (L/3 + 1) minutes. The later rounds of acid are not in the level state and end at a save and load. |
| Melf's Minute Meteors | 37 | 0x8F021 |  |
| Prayer | 38 | 0x8F078, 0x56D6A |  |
| Protection From Evil | 39 | 0x8F116, 0x2AD36 |  |
| Protection From Fire | 40 | 0x8F1B2 |  |
| Rary's Mnemonic Enhancer | 41 | 0x8F21D |  |
| Resist Cold | 42 | 0x8F2FA |  |
| Resist Fire | 43 | 0x8F3CD |  |
| Scare | 44 | 0x8F467 |  |
| Shield | 45 | 0x8F6AE, 0xB0659 |  |
| Sleep | 46 | 0x8F766 |  |
| Slow | 47 | 0x8FAD8 |  |
| Spider Climb | 48 | 0x8FBEE, 0xB3038 |  |
| Stone Skin | 49 | 0x8FC7A, 0x2AE44 |  |
| Strength | 50 | 0x8FCFA | The time L x 3600 s overflows the 16.16 fixed point timer from L = 10 on. |
| Burning Hands | 51 | 0x8E4F6 | The line is a second Burning Hands (cold, ice.bbm), but the case is Find Traps: Find/Remove Traps counts as 100% and the search runs each frame. The line is type AREA and not self-cast: it fires one missile and gives the effect to everyone in the area at the hit. The creature weapon Ice Shards (weapon 79) casts it. |
| Hold Person | 52 | 0x8E85A |  |
| Protection From Evil | 53 | 0x8F116 |  |
| Detect Magic | 54 | 0x8E019 |  |
| Dispel Magic | 55 | 0x8E0B5 |  |

## Item code

| Item | Code |
|---|---|
| Potion of Agility | case 0x48 of 0x37A6A |
| Potion of Anti-Magic | case 0x49 |
| Potion of Dragon's Blood | case 0x4A |
| Potion of Extra-Healing | case 0x4B |
| Potion of Fire Resistance | case 0x4C |
| Potion of Flying | case 0x4D |
| Potion of Freedom | case 0x4E |
| Potion of Healing | case 0x4F |
| Potion of Hill Giant Strength | case 0x50 |
| Poshun uv Hil Gient Inteljuns | case 0x51 |
| Potion of Infravision | case 0x52 |
| Potion of Agility | case 0x53 |
| Potion of Invulnerability | case 0x54, 0x2A24A |
| Potion of Jumping | case 0x55 |
| Potion of Luck | case 0x56, 0x2A87B (P+0x1A58, day clock bit P+0x83) |
| Potion of Speed | case 0x57 |
| Potion of Toughening | case 0x58, table 0x2FACC |
| Gem of Curing | case 2 of 0x37A6A (0x3890F) |
| Scroll, thief scroll | cases 0x66 and 0x7F of 0x37A6A, text screen 0x9DC42 |
| Cursed Scroll | case 0x6A of 0x37A6A |
| Spider Pieces | cases 0x12 to 0x1A of 0x37A6A |
| Worn items | the item bits of 0xAFB55 |
| Weapon powers | 0x2AB9F, 0x2B1F2, 0xB337E, 0xAFB55, 0xB038F |

## Other rules

| Rule | Code |
|---|---|
| Character: 7 bonus points | 0x89B95 |
| Character: start hit points, two classes | 0x8BA3A |
| Character: start items and spells | 0x8BB91, 0x8BEBC, lists at 0x13F6CD |
| Level cap 18 (a level is raised while level + 1 < 18) | 0xAF43A |
| Hit points of a new level: rand() % (die - die/2 + 1) + die/2 | 0xAF694 |
| THAC0 at level + 1, index at most 17 | 0xAF605 |
| Saving throws: class and level only | 0xAE596 |
| Infravision by race | 0x54632 |
| Sleep resistance of elves and half-elves | 0x8F766 |
| Scare save of elves, half-elves and clerics | 0x8F467 |
| Move Silently of elves, drow and halflings | 0xB4196 |
| Find/Remove Traps 50% of dwarves | 0x8BDE5 |
| Infravision spell and ring: race byte 0 (human, half-elf) | 0x8EBE8, 0xB0968 |
| Racial search for secret doors | 0xB3ECE |
| Mage spell refused in armor without MAGIC_OK | 0x41A4D |
| Spell slots filled by a rest and a new level | 0x3551B, 0x3575B |
| Wisdom divides Fear, Scare, Hold Person and the Color Spray stun on the player | 0x8DAA2, 0x8E338, 0x8E8FA, 0x8F57F |
| Charisma market prices | 0x86F75 |
| Thief skills | 0xB3038, 0xB31BD (Open Locks), 0xB3400, 0xB4196 (Move Silently), 0xB333F (Hide In Shadows), 0x951DE (Climb Walls), 0xB337E (backstab), worn items 0xAFB55 |
| Turn undead; the Cloak of Lathandar as a cleric of level 7 | 0xADC46, table 0xA6487; 0xADCB3 |
| Rest place: again after 300 s | 0x3E1F6 |
| Armor class order and limits | 0xAFB55, armor table 0x145C04 |
| Melee swing max(fire_wait, 1.0) s, Slow doubles it | 0x441E9 |
| Missile fire rate fire_wait (default 0.25 s, 0x207E7) | 0x56A0D |
| Weapon resistant creatures and the magic flag | 0x29D9D |
| Thrown and other missiles take the crossbow bonus; arrows the bow bonus | 0x2AB0A |
| Critical hit rolls twice; fumble drop | 0x29A9C, 0xAE837 |
| Wand and scroll cast, charges | 0x56A0D, 0xB7084 |
| Caster level of a spell, wand or scroll | 0x91EC1 |
| Spell items learned on pick up | 0xB69AD |
| Spell items in hot key boxes (39, 40, 53 for all) | 0x3533C |

## Rules found in the code

These rules were open questions of the reverse engineering. Each was decided from the 1.3 code.

| Rule | Evidence |
|---|---|
| Fireball, Lightning Bolt and Melf's Acid Arrows do only the damage per level (6, 6, 4 per level). | The count of the 0-sided dice is set by the cases 0x8E592, 0x8EEAB, 0x8EFE0. 0x91BC3 divides by the sides with `idiv dword ptr [esp]` (0x91C25, 0x91C8E, 0x91CEC, 0x91D4E). The divide error handler of div0.asm (div0_init(1) at 0xB8323, handler 0xF6D94, saturate mode, no lists) returns remainder 0 and, because it decodes the SIB form wrongly, resumes after the next instruction `inc edx`. So each 0-sided die adds 0. Emulated from 0xF6E18 for all four addresses. |
| Arrows +1 do 1d6+1, Arrows +2 1d6+2, Magic Arrow 1d6. | The lines have no `damage_dice`. The `$WEAPON` reader 0x209F3 calls 0x207E7 first, which sets sides 6 and count 1 (0x208D7, 0x208DB). 0x2AF5E rolls them (0x2B077) and adds `damage_bonus` (0x2B1E7). |
| The Short Sword of Quickness never casts Haste. | `PC_spell` (Weapon_info+0x3A) is read only in 0x56A0D (0x56B1C, 0x56CA4). Its one caller 0x44300 calls it only for a spell (type 0x11) or a weapon with `attack_type` 0 (0x44423 to 0x44445). The sword is a melee weapon (default `attack_type` 1). |
| The Short Bow of Speed has no Haste. | `pc_spell1` of an `$OBJECT` line is stored only (docs/formats/tbl.md). |
| Gem of Curing: one use at the start, one more for each mission. | 0x3891B: the use counter P+0x1D4D73 must be <= 0x8445A(), the mission number 0x13E588 (0 at a new game, 0x82BC7; the next mission at Khelben, 0x83E5E). 0x389E0 adds 1. No other code writes the counter. |
| The Scroll shows Khelben's mission summary; found Scrolls show their own text. | Case 0x66 calls 0x9DC42 with the count of the item. 0x9CEA3: count 0 (the Scroll of a new character) takes the mission blurb table 0x1451E5[mission]; another count n takes the text table 0x144FE5[n] (0x144DE5[n], longer texts, in the high resolution). Both hold entries of `FETXT` (for example 271 "Quest One: Corner the Kobolds", 141 "A Brief History of Undermountain"). The levels give Scrolls counts 2 to 27. |
| The thief scroll shows a picture clue. | Case 0x7F calls 0x9DC42(1): text 0x144FE5[1] = `FETXT` 270, which is the picture markup `~pc3`. |
| The Lantern gives no light. | Its `player_light` (Misc_info at 0x19BAF0 + 0x44 x item) is written only by the reader 0x23780 (0x23B5D); `lightcast` is stored only. 0x37A6A has no case for item 0 (0x37DAE). |
| Spider Piece 21 does nothing. | 0x37A6A has no case for item 0x15 (0x37DA1 jumps to the end 0x396A0). The mission switch 0x83EF5 does not ask for it. |
| Thief skill points: 20 per thief level, 20 more at the first visit. | Talking to Mirt (TEX 905) in level 0: 0xABB53 gives (thief level - P+0x1A53) x 20 points, + 20 if P+0x1A53 is 0, into P+0x1AB3, and opens the screen 0xB5B49. 0xB44B4 adds 1 per point, not above 95; 0xB4ECF limits one skill to half of the points (at least 1). |
| Where 1.3 enforces the class flags. | 0x3533C tests the class bits of an item entry (byte 3) against the classes (0x352F7). It is called when the cursor takes an item (0x30344, 0x312C3: no wear bits, so no slot takes it), for the hot key boxes (0x304B7, 0x31A67), the paper doll figure (0x35CFB), the hand (0x5453A) and the market (0x87649, 0x877BD). The texts 825 "You cannot use this object." and 828 "You cannot use this armor." are pickup refusals (0x28220, 0x284D7) when the item cannot be added. |
| The Fireball blindness of the readme comes only from a fire trap. | The blind and deaf code for Fireball is in the area function 0x90CEF. Every caller tests the area flag of the spell (Spell_info+0x36 bit 0), which Fireball (type TARGET) does not have, except 0xA6F51 and 0xA6F61: the fire trap object 0x29 of level 0 ("You set off a fire trap!!!"). |
| Fear moves the view of a frightened player. | 0x8E2D8 calls 0x13407 for the player: it gates a creature at the player and makes it the viewer; at the end of Fear 0x903D4 deletes it and moves the player to its segment. |
| Sleep resistance of people. | 0x8F840: a creature with Robot_info+0xD9 bit 3 (names starting with rf, rm, av or dro, set at 0x1F448) resists on d10 <= 9. |

## Corrections of ASCENT

ASCENT corrects these defects of 1.3. The option turns the correction off.

| Setting | Option | Correction |
|---|---|---|
| Dtu_fix_multiclass_thac0 | -origchar | Two classes take the better THAC0, not the worse. |
| Dtu_fix_haste_attack | -origcombat | Haste halves the swing time; 1.3 makes it longer. |
| Dtu_fix_chill_touch | -origcombat | Chill Touch acts on the caster; 1.3 fires it as a missile and it does nothing. |
| Dtu_fix_magic_tint | -origobj | The blue tint of Detect Magic is drawn on all magic things in view; 1.3 draws it mostly on near ones. |
| Dtu_fix_spell_save_repair | -origchar | Saves of older ASCENT versions get their spells moved back from the item list to the spell lists. |
| Dtu_fix_stoneskin_word | -origcombat | Stone Skin keeps your other spell effects. |
| Dtu_fix_rary_manual | -origcombat | Rary's Mnemonic Enhancer follows the manual. |
| Dtu_fix_melf_acid | -origcombat | Melf's Acid Arrows makes an attack roll and burns 2d4 a round for 1 round + 1 per 3 levels, as in AD&D 2nd edition; 1.3 does 4 per level in one hit, save for half. |
| Dtu_fix_wizardry_ring | -origcombat | The Ring of Wizardry doubles the slots once. |
| Dtu_fix_potion_frame | -origcombat | The intelligence potion does not depend on the frame rate. |
| Dtu_fix_luck_coin | -origcombat | The Potion of Luck uses a coin flip, not the day clock. |
| Dtu_fix_guild_peace | -origobj or -origguildpeace | When the Shadow Thieves are at peace with you, their members stay peaceful; 1.3 makes most of them hostile again at the level start. |
| Dtu_fix_kobold_weapon | -origobj | The kobold spellcaster keeps its weapon on a return visit. |
| Dtu_fix_drow5_shields | -origobj or -origdrow5 | The dragon hatchling of the drow level has its 100 hit points; 1.3 reads a wrong table entry. |
| Dtu_fix_scenery_restore | -origobj | Breakable scenery keeps its hit points on a return visit; 1.3 sets it to 1. |
| Dtu_fix_bane_texture | -origobj | Two spinning objects in Bane's level get their own texture; 1.3 takes it from the level played before. |

## Spell line values the game does not use

The spell lines have `range`, `level_range`, `duration` and `level_duration`. The spell code does not read them: a missile flies until it hits or its life ends, and each spell case has its own time. The only reader of `duration` is 0x43E3A, for a spell with `uses` -1 (no line has that); the value it stores is never read. The values, for comparison with the manual:

| Spell | Line | Range | duration | level_duration |
|---|---|---|---|---|
| Abjure | 0 | 60 ft | 3 | - |
| Aid | 1 | 3 ft | 30 | 6 |
| Armor | 2 | 15 ft | -1 | 0 |
| Bless | 3 | 180 ft | 36 | 0 |
| Burning Hands | 4 | 10 ft | 3 | 0 |
| Chill Touch | 5 | 3 ft | 18 | 6 |
| Color Spray | 6 | 120 ft | 10 | 0 |
| Confusion | 7 | 120 ft | 12 | 6 |
| Continual Light (Cleric) | 8 | 360 ft | -1 | 0 |
| Continual Light (Mage) | 9 | 360 ft | -1 | 0 |
| Cure Light Wounds | 10 | 3 ft | -1 | 0 |
| Cure Serious Wounds | 11 | 60 ft | -1 | 0 |
| Detect Magic | 12 | 45 ft | 60 | - |
| Dispel Magic | 13 | 180 ft | -1 | 0 |
| Fear | 14 | 0 ft | 0 | 6 |
| Feather Fall | 15 | 30 ft | 0 | 15 |
| Fireball | 16 | 120 ft | 3 | 0 |
| Flaming Sphere | 17 | 30 ft | -1 | 0 |
| Flame Walk | 18 | 3 ft | 6 | 6 |
| Fly | 19 | 3 ft | - | - |
| Free Action | 20 | 3 ft | 0 | 60 |
| Haste | 21 | 180 ft | 18 | 6 |
| Hold Person | 22 | 360 ft | 0 | 20 |
| Hold Undead | 23 | 90 ft | - | - |
| Improved Invisibility | 24 | 3 ft | 24 | 6 |
| Infravision | 25 | 3 ft | 60 | 12 |
| Invisibility | 26 | 3 ft | 36 | - |
| Jump | 27 | 3 ft | -1 | 0 |
| Knock | 28 | 180 ft | -1 | - |
| Levitate | 29 | 180 ft | 0 | 60 |
| Light (Mage) | 30 | 180 ft | 0 | 60 |
| Light (Cleric) | 31 | 360 ft | 360 | 60 |
| Lightning Bolt | 32 | 120 ft + 30 ft per level | 3 | 0 |
| Magic Missile | 33 | 180 ft + 30 ft per level | 3 | 0 |
| Magical Stone | 34 | 60 ft | 18 | 0 |
| Magical Vestment | 35 | 3 ft | 0 | 30 |
| Melf's Acid Arrows | 36 | 360 ft | 3 | 0 |
| Melf's Minute Meteors | 37 | 60 ft + 30 ft per level | 3 | 0 |
| Prayer | 38 | 3 ft | 0 | 20 |
| Protection From Evil | 39 | 3 ft | 0 | 20 |
| Protection From Fire | 40 | 3 ft | -1 | 0 |
| Rary's Mnemonic Enhancer | 41 | 0 ft | -1 | 0 |
| Resist Cold | 42 | 10 ft | 0 | 10 |
| Resist Fire | 43 | 10 ft | 0 | 10 |
| Scare | 44 | 90 ft + 30 ft per level | - | - |
| Shield | 45 | 0 ft | 0 | 30 |
| Sleep | 46 | 90 ft | 0 | 30 |
| Slow | 47 | 270 ft | 18 | 6 |
| Spider Climb | 48 | 3 ft | 18 | 6 |
| Stone Skin | 49 | 10 ft | -1 | 0 |
| Strength | 50 | 10 ft | 0 | 36 |
| Burning Hands | 51 | 10 ft | 3 | 0 |
| Hold Person | 52 | 360 ft | 0 | 20 |
| Protection From Evil | 53 | 3 ft | 0 | 20 |
| Detect Magic | 54 | 45 ft | 60 | - |
| Dispel Magic | 55 | 180 ft | 3 | 0 |

## Other spell table lines

Lines of the spell table that are not on the spell pages.

| Line name | Line | Why |
|---|---|---|
| Burning Hands | 51 | A data artifact: a second Burning Hands line with the code of Find Traps. The line is a second Burning Hands (cold, ice.bbm), but the case is Find Traps: Find/Remove Traps counts as 100% and the search runs each frame. The line is type AREA and not self-cast: it fires one missile and gives the effect to everyone in the area at the hit. The creature weapon Ice Shards (weapon 79) casts it. |

## Other weapon lines

Lines for spells, traps and creatures, and lines that the tables mark as unused.

| Line | Name | Use |
|---|---|---|
| 0 | Empty hand | the empty hand (1d2 plus strength, from the character record, not the line) |
| 1 | Flare | Flare |
| 2 | Spell Cast | template of a spell cast with the hands |
| 3 | Magic Wand | template of a wand cast |
| 4 | Magic Scroll | template of a scroll cast |
| 5 | Magic Bow | template of a spell arrow |
| 10 | DO NOT USE | named DO NOT USE |
| 13 | Wand of Lightning Bolts | a missile line without pc_spell, 5d6. 0x2B1F2 has code for weapon 13 (+2 to hit and double damage against creatures with Robot_info+0xD9 bit 8, and a use that casts Continual Light, Free Action and Protection From Evil for a Lawful Good character), probably the Drowslayer of the readme; with this line the code is never reached |
| 14 | Black Lightning | Black Lightning (creature) |
| 15 | Bomb | Bomb (trap) |
| 16 | Lava Flames | Lava Flames (trap) |
| 17 | Mini Flames | Mini Flames (trap) |
| 25 | SLow Bomb | Slow Bomb (trap) |
| 26 | fast Bomb | Fast Bomb (trap) |
| 63 | Wand of Genericness | Wand of Genericness |
| 64 | Wand of Genericness | Wand of Genericness |
| 65 | Wand of Genericness | Wand of Genericness |
| 66 | Rod of Genericness | Rod of Genericness |
| 67 | Rod of Genericness | Rod of Genericness |
| 68 | Rod of Genericness | Rod of Genericness |
| 76 | Temp | Temp |
| 77 | Wand | Wand (creature) |
| 78 | Acid Spittle | Acid Spittle (creature) |
| 80 | Myconid Spores | Myconid Spores (creature) |
| 81 | Beholder Burn | Beholder Burn (creature) |
| 82 | Spectator Burn | Spectator Burn (creature) |
| 83 | Spectator Burn | Spectator Burn (creature) |
| 84 | Spectator Burn | Spectator Burn (creature) |
| 85 | Spectator Burn | Spectator Burn (creature) |
| 86 | Spectator Burn | Spectator Burn (creature) |
| 87 | Spectator Burn | Spectator Burn (creature) |
| 88 | Spectator Burn | Spectator Burn (creature) |
| 79 | Ice Shards | creature weapon; casts spell line 51 (Find Traps) |

## Item line values the game does not use

- Sword of W'hin: `ac_adjustment`, `adjust_strength`, `adjust_dexterity`. Its powers are code for the item number.
- Flame Arrow: `levels_per_use=5`.
- Armoring: `pc_spell=2` (Armor). The code sets an item bit that nothing reads.
- Ring of Warmth: `pc_spell=42`. Its power is code for the item number.
- Glim-Gauntlet: `player_light=1`. Lantern: `player_light=3`, `lightcast=3`.
- Gloves, Glim-Gauntlet, Gauntlets of Ogre Power, Elven Cloak: the AC bonus is in the executable table 0x145C04 only; the lines have no `armor_class_decrement`. Where a line has one, it agrees with the table.
- Potions: `pc_spell2`, `duration` and the `set_` keywords. Each potion is code for its number.
- Worn items: `pc_spell`, `set_strength` and similar. Each effect is code for the item number.
- Magic Missile: `damage_bonus=1`.

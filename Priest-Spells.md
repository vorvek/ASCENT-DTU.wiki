# Priest spells

Cleric spells (the manual says priest). Each row has all the rules of one spell. "Level" in a row means your cleric level.

- Cast: the cast time in game seconds (the AD&D casting time: one second for each segment, 60 for a round, 600 for a turn). The game sets it for each spell; the cast times of the spell table files are not used. A hit on you while you cast stops the spell, and the slot is lost. A scroll or a wand casts at once.
- Target: "You" means the spell acts on you. The other spells fire a missile that flies 50 ft per second until it hits something, for at most 30 seconds (1500 ft) unless the row says less. The spell acts on what the missile hits.
- Area: an area spell acts on each creature and player within the distance of its center (you, or the place where the missile lands) that the center can see. "Everything" in a row: also items on the floor, scenery and spell missiles.
- Save: the target's saving throw against spells ([[Classes]]). Half: half damage. Negates: no effect.
- Damage to creatures is reduced by their immunities, and damage to you by Resist Fire, Flame Walk and Protection From Fire.

## Level 1

First slot at class level 1.

|   | Spell | Cast | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| <img src="icons/icon-83.png" alt="Bless"> | Bless | 60 s | You | 6 minutes | None | +1 to hit. |
| <img src="icons/icon-89.png" alt="Cure Light Wounds"> | Cure Light Wounds | 5 s | You | Instant | None | +1d8 hit points, up to your maximum. No effect on undead or extraplanar creatures. Extra hit points of Aid stay (the original 1.3 game takes them away). |
| <img src="icons/icon-91.png" alt="Detect Magic"> | Detect Magic | 60 s | You | 10 minutes | None | Magic things in view are drawn in shades of blue: spell scrolls, magic weapons and armor, potions, keys and quest items, magic scenery, spell missiles in flight, and false walls that you can walk through. Creatures and your own items do not change. The original 1.3 game shows the tint mostly on near items and walls, because of a drawing defect; ASCENT corrects this. |
| <img src="icons/icon-110.png" alt="Light (Cleric)"> | Light (Cleric) | 4 s | Everyone within 1.5 ft of where the missile lands | 60 minutes + 10 per level | Negates | A light appears where the missile lands for the duration. Each creature or player in the area, except you and the blind, is blind for the duration unless it saves. A light-sensitive creature that fails also takes 1d6 damage. |
| <img src="icons/icon-113.png" alt="Magical Stone"> | Magical Stone | 4 s | 1d3 stones; each hits one creature | Instant | Half | 1d4 damage per stone, 2d4 against undead. |
| <img src="icons/icon-118.png" alt="Protection From Evil"> | Protection From Evil | 4 s | You | 3 minutes per level | None | Attacks of extraplanar creatures miss you; other creatures get -2 to hit you. Your attack on an extraplanar creature ends the spell. |

## Level 2

First slot at class level 3.

|   | Spell | Cast | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| <img src="icons/icon-81.png" alt="Aid"> | Aid | 5 s | You | 1 minute + 1 per level | None | +1d8 hit points, even above your maximum, and Bless (+1 to hit) for the duration. When it ends, hit points above your maximum are lost. |
| <img src="icons/icon-78.png" alt="Find Traps"> | Find Traps | 5 s | You | 30 minutes | None | Find/Remove Traps counts as 100 percent, and the search for traps runs all the time. |
| <img src="icons/icon-102.png" alt="Hold Person"> | Hold Person | 5 s | Everyone within 20 ft of where the missile lands | 2 minutes per level | Negates | Only humanoid creatures and players; not undead, not with Free Action. The target cannot move. Each cast holds at most 1d4 targets; a target that saves does not count. Each attack on a held target hits with no attack roll; the hold stays. The original 1.3 game rolls; ASCENT follows AD&D 2nd edition. On you the hold lasts 6 to 18 seconds (with Caster AI a hold that a creature casts lasts 10 seconds at most, and no creature holds you again until 12 seconds after a hold ends, [[Monster-Behavior]]), and you cannot move, turn, look up or down, attack, cast or use an item, except a Potion of Freedom, which ends it. The original 1.3 game holds you for 2 minutes per level divided by half your Wisdom and lets you attack and cast; ASCENT corrects this. |
| <img src="icons/icon-122.png" alt="Resist Fire"> | Resist Fire | 5 s | You | 1 minute per level | None | Fire damage to you is halved. |
| <img src="icons/icon-202.png" alt="Spiritual Hammer"> | Spiritual Hammer | 5 s | You | 1 minute per level | None | **New in ASCENT-DTU.** A blue throwing hammer of force is the weapon in your hand while the spell lasts. Your attack throws it: 1d4 + 1 damage at the rate of the Throwing Hammer, and +1 to hit and damage for each 6 levels (at most +3). It never runs out and is a magic weapon, so it hurts the creatures that only magic weapons hurt. The weapon that you held stays in your inventory and is in your hand again when the spell ends. The spell ends when you take another item or a spell into your hand, and at a fumble that would drop the weapon. The hammer is no item: it cannot be dropped, sold or put into a hot key box. AD&D 2nd edition has a hammer that the priest directs at a distance for 3 rounds + 1 per level; ASCENT follows Baldur's Gate. These spell effects end at a rest, at a level change and by Dispel Magic, and a saved game does not keep them. |

## Level 3

First slot at class level 5.

|   | Spell | Cast | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| <img src="icons/icon-88.png" alt="Continual Light (Cleric)"> | Continual Light (Cleric) | 6 s | Everyone within 1.5 ft of where the missile lands | No end | Negates | A bright light appears where the missile lands and stays. Each creature or player in the area, except you and the blind, is blind with no end unless it saves. Cure Blindness or Deafness ends the blindness. |
| <img src="icons/icon-121.png" alt="Cure Blindness or Deafness"> | Cure Blindness or Deafness | 60 s | You | Instant | None | Cures your blindness and deafness. It gives no cold resistance, despite its name. Nothing happens if you are neither blind nor deaf. |
| <img src="icons/icon-92.png" alt="Dispel Magic"> | Dispel Magic | 6 s | Everything within 30 ft of where the missile lands | Instant | None | The target loses all its spell effects, with no save. It also acts on things: a spell missile is destroyed unless it saves (d20 >= 10), a potion on the floor breaks on d20 >= 23 - your level, magic scenery breaks unless it saves, and a spell light goes out unless it saves. It is no attack: a creature that is not hostile is not woken and stays at peace, and its friends are not alerted. The original 1.3 game makes it hostile; ASCENT corrects this. |
| <img src="icons/icon-97.png" alt="Flame Walk"> | Flame Walk | 5 s | You | 1 minute + 1 per level | None | Fire damage to you is halved, as with Resist Fire. |
| <img src="icons/icon-114.png" alt="Magical Vestment"> | Magical Vestment | 60 s | You | 5 minutes per level | None | Your armor class becomes at most 6 at levels 1 and 2, 5 at levels 3 to 7, 4 at levels 8 to 10, 3 at levels 11 to 13, 2 at levels 14 to 16, 1 at levels 17 and 18, before the Dexterity adjustment. |
| <img src="icons/icon-117.png" alt="Prayer"> | Prayer | 6 s | You | 1 minute per level | None | Bless (+1 to hit) on you only. |
| <img src="icons/icon-119.png" alt="Protection From Fire"> | Protection From Fire | 6 s | You | Until used up | None | Absorbs 12 points of fire damage per level before you take any. A second cast does nothing while points are left. |

## Level 4

First slot at class level 7.

|   | Spell | Cast | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| <img src="icons/icon-80.png" alt="Abjure"> | Abjure | 7 s | One extraplanar creature | Instant | See effect | Works only on an extraplanar creature. It works on a d20 roll of 11 - your level + the creature's level or more (1 to 20). Then the creature dies on d100 >= 70 + 2 x its level; otherwise it leaves the level, and you get no experience for it. |
| <img src="icons/icon-90.png" alt="Cure Serious Wounds"> | Cure Serious Wounds | 7 s | You | Instant | None | +3 to 17 hit points, up to your maximum. No effect on undead or extraplanar creatures. Extra hit points of Aid stay (the original 1.3 game takes them away). |
| <img src="icons/icon-100.png" alt="Free Action"> | Free Action | 7 s | You | 10 minutes per level | None | Ends Hold. Hold Person and the stun of Color Spray do not work on you, and nothing slows your movement. |
| <img src="icons/icon-98.png" alt="Produce Fire"> | Produce Fire | 7 s | Everything within 12 ft of where the missile lands | Instant | Half | 1d4 + 1 per level fire damage. Scenery in the area can break. |

## New spells of ASCENT-DTU

Spiritual Hammer is new in ASCENT-DTU: the original game, version 1.3, does not have it.

A cleric gets Spiritual Hammer with the other cleric spells of its level, at the level up that gives the first slot of that level; a saved game of a cleric who has that level gets it at the next level start. No scroll of it lies in the dungeon. The drow priestesses of Caster AI cast it too ([[Monster-Behavior]]).

## Differs from the manual

- Prayer: the manual adds penalties to enemies and bonuses to damage and saves. The game gives only Bless (+1 to hit) to you.
- Resist Cold is not in the game: its line is Cure Blindness or Deafness, a new spell of the 1.3 readme.
- Flame Walk halves fire damage; the manual says it stops normal fire.
- Magical Stone: the manual says three stones; the game 1d3.
- Magical Vestment: the manual gives the armor class of chain mail (5); the game gives 6 at levels 1 and 2, 5 up to level 7, and better at higher levels.
- The manual lists Silence, 15' Radius (level 2). There is no such spell.
- Produce Fire (a new spell of the 1.3 readme) is a level 4 spell that bursts like a small Fireball; the manual gives a fire in the hand.
- Protection From Fire also has the mark of a mage. In the original 1.3 game a mage learns it from a scroll but cannot cast it; in ASCENT a mage keeps it as a scroll ([[Scrolls]]).

Where these numbers come from: [[Sources]].

# Priest spells

Cleric spells (the manual says priest). Each row has all the rules of one spell. "Level" in a row means your cleric level.

- Cast: the cast time in game seconds (the AD&D casting time: one second for each segment, 60 for a round, 600 for a turn). The executable sets it for each spell; the cast_time values of the spell table are not used. A hit on you while you cast stops the spell, and the slot is lost. A scroll or a wand casts at once.
- Range: "You" means the spell acts on you. The other spells fire missiles that fly 50 ft per second until they hit something, for 30 seconds (1500 ft) unless the row says less. The spell acts on what the missile hits.
- Save: the target's saving throw against spells ([[Classes]]). Half: half damage. Negates: no effect.
- Damage to creatures is reduced by their immunities, and damage to you by Resist Fire, Flame Walk and Protection From Fire.

## Level 1

First slot at class level 1.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Bless | 60 s | You | You | 6 minutes | None | +1 to hit. |
| Cure Light Wounds | 5 s | You | You | Instant | None | +1d8 hit points, up to your maximum. No effect on undead or extraplanar creatures. |
| Detect Magic | 60 s | You | You | 10 minutes | None | Magic things in view are drawn in shades of blue: spell scrolls, magic weapons and armor, potions, keys and quest items, magic scenery, spell missiles in flight, and false walls that you can walk through. Creatures and your own items do not change. The original 1.3 game shows the tint mostly on near items and walls, because of a drawing defect; ASCENT corrects this. |
| Light (Cleric) | 4 s | You | Everyone within 8 ft of you | 60 minutes + 10 per level | Negates | A light (brightness 20) appears where you stand for the duration. Each creature or player in the area, except you and the blind, is blind for the duration unless it saves. Light-sensitive creatures take 1d6 damage. |
| Magical Stone | 4 s | 1500 ft | 1d3 stones; each hits one creature | Instant | Half | 1d4 damage per stone, 2d4 against undead. |
| Protection From Evil | 4 s | You | You | 3 minutes per level | None | Attacks of extraplanar creatures miss you; other creatures get -2 to hit you. Your attack on an extraplanar creature ends the spell. |

## Level 2

First slot at class level 3.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Aid | 5 s | You | You | 1 minute + 1 per level | None | +1d8 hit points, even above your maximum, and Bless (+1 to hit) for the duration. When it ends, hit points above your maximum are lost. |
| Hold Person | 5 s | 1500 ft | The creature the missile hits | 2 minutes per level | Negates | Only humanoid creatures and players; not undead, not with Free Action. The target cannot move. On a player the time is divided by half the Wisdom. |
| Resist Cold | 60 s | You | You | Instant | None | Cures your blindness and deafness. It gives no cold resistance, despite its name. Nothing happens if you are neither blind nor deaf. |
| Resist Fire | 5 s | You | You | 1 minute per level | None | Fire damage to you is halved. |

## Level 3

First slot at class level 5.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Continual Light (Cleric) | 6 s | You | Everyone within 8 ft of you | No end | Negates | A light (brightness 60) appears where you stand and stays. Each creature or player in the area, except you and the blind, is blinded with no end unless it saves. Light-sensitive creatures would also take the damage of the spell, which is 0. |
| Dispel Magic | 6 s | 1500 ft | The target the missile hits | Instant | None | The target loses all its spell effects, with no save. It also acts on things: a spell missile is destroyed unless it saves (d20 >= 10), a potion on the floor breaks on d20 >= 23 - your level, magic scenery breaks unless it saves, and a spell light goes out unless it saves. |
| Flame Walk | 5 s | You | You | 1 minute + 1 per level | None | Fire damage to you is halved, as with Resist Fire. |
| Magical Vestment | 60 s | You | You | 5 minutes per level | None | Your armor class becomes at most 6 at levels 1 and 2, 5 at levels 3 to 7, 4 at levels 8 to 10, 3 at levels 11 to 13, 2 at levels 14 to 16, 1 at levels 17 and 18, before the Dexterity adjustment. |
| Prayer | 6 s | You | You | 1 minute per level | None | Bless (+1 to hit) on you only. |
| Protection From Fire | 6 s | You | You | Until used up | None | Absorbs 12 points of fire damage per level before you take any. Cast it again to add more. |

## Level 4

First slot at class level 7.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Abjure | 7 s | 1500 ft | One extraplanar creature | Instant | See effect | Works only on an extraplanar creature. It works on a d20 roll of 11 - your level + the creature's level or more (1 to 20). Then the creature dies on d100 >= 70 + 2 x its level; otherwise it leaves the level, and you get no experience for it. |
| Cure Serious Wounds | 7 s | You | You | Instant | None | +3 to 17 hit points, up to your maximum. No effect on undead or extraplanar creatures. |
| Free Action | 7 s | You | You | 10 minutes per level | None | Ends Hold. Hold Person and the stun of Color Spray do not work on you, and nothing slows your movement. |

## Differs from the manual

- Prayer: the manual adds penalties to enemies and bonuses to damage and saves. The game gives only Bless (+1 to hit) to you.
- Resist Cold cures blindness and deafness instead. The 1.3 readme lists Cure Blindness or Deafness as a new spell.
- Flame Walk halves fire damage; the manual says it stops normal fire.
- Magical Stone: the manual says three stones; the game 1d3.
- Magical Vestment: the manual gives the armor class of chain mail (5); the game gives 6 at levels 1 and 2, 5 up to level 7, and better at higher levels.
- The manual lists Silence, 15' Radius (level 2). There is no such spell.
- The manual says a priest gets every spell of a new spell level. Clerics find their spells as items.
- The 1.3 readme names a new spell Produce Fire. There is no such spell.

Where these numbers come from: [[Sources]].

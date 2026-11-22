# Wizard spells

Mage spells (the manual says wizard). Each row has all the rules of one spell. "Level" in a row means your mage level.

- Cast: the cast time in game seconds (the AD&D casting time: one second for each segment, 60 for a round, 600 for a turn). The executable sets it for each spell; the cast_time values of the spell table are not used. A hit on you while you cast stops the spell, and the slot is lost. A scroll or a wand casts at once.
- Range: "You" means the spell acts on you. The other spells fire missiles that fly 50 ft per second until they hit something, for 30 seconds (1500 ft) unless the row says less. The spell acts on what the missile hits.
- Save: the target's saving throw against spells ([[Classes]]). Half: half damage. Negates: no effect.
- Damage to creatures is reduced by their immunities, and damage to you by Resist Fire, Flame Walk and Protection From Fire.

## Level 1

First slot at class level 1.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Armor | 60 s | You | You | Until used up | None | Your armor class becomes at most 6, before the Dexterity adjustment. The spell ends when weapon hits on you add up to 8 damage + 1 per level. You still take that damage. Spell damage does not count. |
| Burning Hands | 1 s | 1500 ft | 6 missiles; each hits everyone within 5 ft of where it lands | Instant | Half | 1d3 fire damage + 2 per level to each creature or player in the area, except you. |
| Chill Touch | 1 s | You | You | 3 minutes + 1 per level | Negates (each hit) | Each of your melee hits forces a saving throw. If the target fails, it takes +1d4 damage; an undead target is frightened (Fear) for 1d4 minutes + 1 per level instead. The Sword of W'hin gives the same effect. The original 1.3 game fires the spell as a missile at others, so casting it does nothing; ASCENT corrects this. |
| Color Spray | 1 s | 1500 ft | 1d6 missiles; each hits everyone within 20 ft of where it lands | See effect | Only a target above your level, or of level 6 or more | Not on blind creatures. A target of your level or lower falls asleep for 2 to 8 minutes; a player is also blind for that time. Up to 2 levels above yours: blind for 1d4 minutes. Higher: stunned for 1 minute, unless it has Free Action. |
| Detect Magic | 1 s | You | You | 2 minutes per level | None | Magic things in view are drawn in shades of blue: spell scrolls, magic weapons and armor, potions, keys and quest items, magic scenery, spell missiles in flight, and false walls that you can walk through. Creatures and your own items do not change. The original 1.3 game shows the tint mostly on near items and walls, because of a drawing defect; ASCENT corrects this. |
| Feather Fall | 1 s | You | You | 1 minute per level | None | You fall slowly, at most 7.5 ft per second. No message when it ends. |
| Jump | 1 s | You | You | 1d3 minutes + 1 per level | None | You jump higher: jump strength 2.0 instead of 1.5. |
| Light (Mage) | 1 s | You | Everyone within 8 ft of you | 10 minutes per level | Negates | A light (brightness 20) appears where you stand for the duration. Each creature or player in the area, except you and the blind, is blind for the duration unless it saves. Light-sensitive creatures take 1d6 damage. |
| Magic Missile | 1 s | 1500 ft | 1 missile, +1 at levels 2, 4, 6 and 8 (at most 5) | Instant | Half | 1d4 damage per missile. The missiles home in on the target when a mage casts them. No damage to a target protected by Shield. |
| Protection From Evil | 1 s | You | You | 2 minutes per level | None | Attacks of extraplanar creatures miss you; other creatures get -2 to hit you. Your attack on an extraplanar creature ends the spell. |
| Shield | 1 s | You | You | 5 minutes per level | None | Your armor class becomes at most 3, before the Dexterity adjustment. Magic Missile does no damage to you. |
| Sleep | 1 s | 1500 ft | The creature the missile hits | 5 minutes per level | See effect | Only targets of level 3 or lower; not undead or creatures immune to sleep. Each cast has a pool of 4 to 16 (an even number). A creature costs a quarter of its maximum hit points, a player 2 per level; if the pool is too small, the target stays awake. An elf resists 9 times in 10, a half-elf 3 times in 10, people 9 times in 10. A sleeping player is also blind. A melee hit wakes the sleeper and always hits. |
| Spider Climb | 1 s | You | You | 3 minutes + 1 per level | None | Climb Walls counts as 100%. |

## Level 2

First slot at class level 3.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Continual Light (Mage) | 2 s | You | Everyone within 8 ft of you | No end | Negates | A light (brightness 60) appears where you stand and stays. Each creature or player in the area, except you and the blind, is blinded with no end unless it saves. Light-sensitive creatures would also take the damage of the spell, which is 0. |
| Flaming Sphere | 7 s | 1500 ft | The creature the missile hits | Instant | Half | No damage: the spell has no damage dice. Scenery that it hits can break. |
| Invisibility | 2 s | You | You | Until you attack | None | Creatures do not see you. Ends when you make a weapon attack or cast a spell missile. No effect while you have Improved Invisibility. Open Locks -15% while invisible. |
| Knock | 1 s | You | You | Instant | None | Has no effect: the spell is cast on yourself, so no missile flies. A Knock missile would open the door it hits, also a locked one, unless the lock is magic. |
| Levitate | 2 s | You | You | 10 minutes per level | None | You float and move only up and down. You cannot cast spells while you levitate. |
| Melf's Acid Arrows | 2 s | 3000 ft + 3000 ft per 3 levels | 1 arrow | 1 round + 1 per 3 levels | None | One acid arrow. It hits on an attack roll with the THAC0 of a fighter of your level against the armor class of the target (a natural 1 misses, a natural 20 hits). A hit does 2d4 acid damage at once and 2d4 more at the start of each of the next rounds: 1 round at levels 1-2, 2 rounds at levels 3-5, 3 at levels 6-8, and so on (a round is 1 minute). The acid stops when the target dies. Acid stops regeneration. The original 1.3 game has no attack roll and does 4 acid damage per level in one hit, with a saving throw for half; ASCENT corrects this. |
| Scare | 2 s | 1500 ft | The creature the missile hits | 1d4 minutes + 1 per level | Elves, half-elves, clerics and people only | Only targets of level 6 or lower; not undead, extraplanar creatures or creatures that cannot be scared. The target flees and drops its weapon half of the time. |
| Strength | 10 min | You | You | 1 hour per level | None | Strength +1d8 for a fighter (above 18 each point adds 10 percent, up to 18/00); +1d6 for a thief or cleric and +1d4 for a mage, at most 18. From caster level 10 on the spell ends at once (1.3 and ASCENT). |

## Level 3

First slot at class level 5.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Dispel Magic | 3 s | You | You | Instant | None | In 1.3 the mage version is cast on yourself: all your spell effects and potion effects end. |
| Fireball | 3 s | 1500 ft | The creature the missile hits | Instant | Half | 6 fire damage per level. Scenery that it hits can break. |
| Fly | 3 s | You | You | 10 to 60 minutes + 10 per level | None | You fly. |
| Haste | 3 s | You | You | 3 minutes + 1 per level | None | Ends Slow. You move twice as fast. The original 1.3 game makes each melee swing half again as long; ASCENT corrects this and halves the swing time. |
| Hold Person | 3 s | 1500 ft | The creature the missile hits | 2 minutes per level | Negates | Only humanoid creatures and players; not undead, not with Free Action. The target cannot move. On a player the time is divided by half the Wisdom. |
| Hold Undead | 5 s | 1500 ft | The creature the missile hits | 1d4 minutes + 1 per level | Only a target above level 2 | Only undead of your level or lower. The target cannot move. |
| Infravision | 60 s | You | You | 2 hours + 1 per level | None | Lets you turn on infravision (key N). Works only for a human or half-elf; the other races have infravision already. |
| Lightning Bolt | 3 s | 100 ft | The creature the missile hits | Instant | Half | 6 electric damage per level. No damage to creatures immune to electricity. Scenery that it hits can break. |
| Melf's Minute Meteors | 3 s | 1500 ft | 1 meteor per level (at most 5) | Instant | Half | 1d4 damage per meteor. Scenery that it hits can break. |
| Slow | 3 s | 1500 ft | The creature the missile hits | 3 minutes + 1 per level | Negates | Ends Haste. Armor class +4 (at most 10), -4 to hit, half move speed, and each swing takes twice as long. |

## Level 4

First slot at class level 7.

| Spell | Cast | Range | Target | Duration | Save | Effect |
|---|---|---|---|---|---|---|
| Confusion | 4 s | 1500 ft | 1d4 missiles + 1 per level; each affects the creature it hits | 2 minutes + 1 per level | Negates | A creature stops being hostile. A player loses control. |
| Fear | 4 s | 1500 ft | The creature the missile hits | 1 minute per level | Negates | Not on undead or creatures that cannot be scared. The target flees. A creature drops its weapon on d100 <= 65 - 5 x its level. A player is held and may drop the weapon; on a player the time is divided by half the Wisdom. A frightened player also loses the view: it follows a creature that runs off, and when Fear ends the player stands where that creature went. |
| Improved Invisibility | 4 s | You | You | 4 minutes + 1 per level | None | Creatures do not see you, even while you attack. Open Locks -15% while invisible. |
| Rary's Mnemonic Enhancer | 10 min | You | You | See effect | None | Choose three more level 1 slots, one level 1 and one level 2 slot, or one level 3 slot. The next rest fills them. The original 1.3 game allows one cast only and keeps the slots until Dispel Magic or a Potion of Anti-Magic; ASCENT corrects this to the rule of the manual: each cast adds slots, and the rest after the next one ends them. |
| Stone Skin | 1 s | You | You | 1d4 hits + 1 per 2 levels | None | Each melee hit on you does no damage until the hits are used up. The original 1.3 game also ends all your other spell effects when you cast it; ASCENT corrects this. |

## Differs from the manual

- Knock has no effect when you cast it. Chill Touch also has none in 1.3; ASCENT corrects this.
- The manual lists Flame Arrow (level 3). There is no such spell. The Flame Arrow is a magic missile weapon (1d6 + 4d6 fire, mage only, [[Weapons]]).
- Fireball: the 1.3 readme says that a Fireball that bursts close may blind or deafen. In the game only the fire trap of the Yawning Portal does that: within 3 ft, it blinds you for 1 second to 30 minutes even if you make your save (the save only stops the message and the flash), and a failed save against petrification deafens you until cured.
- Magic Missile: the manual gives 2 missiles at level 3; the game at level 2.
- Melf's Minute Meteors: the manual says one per level; the game gives at most 5.
- Sleep: the manual says level 5 or more is safe; the game spares level 4 and up.
- Scare: the manual says level 6 or more is safe and it is an area spell; the game affects level 6 and lower, one target.
- Stone Skin: the manual says 1 to 4 attacks; the game 1d4 + 1 per 2 levels.
- Haste: the manual says faster attacks. The original 1.3 game makes them slower; ASCENT corrects this.
- Fly: the manual says it lingers a random time; the game has a random duration and no extra time.

Where these numbers come from: [[Sources]].

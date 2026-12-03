# Monster behavior (ASCENT-DTU)

Two settings of the Improvements menu change how the creatures act: "Improved AI" and "Caster AI". Both are on by default. With both off the creatures act as in the original game, version 1.3. This page names no places.

## Improved AI

In the original game a creature that fights hand to hand notices you through a closed door or a wall when you are near, every creature that can open doors walks to the doors, also a peaceful one, and a sword or an arrow reaches through a closed door. Improved AI changes this:

- **Sight.** A creature sees you along a straight line from its eyes with no wall and no closed door in the way. An illusory wall does not stop the sight. A creature that faces away from you notices you only now and then.
- **Hearing.** A creature that fights hand to hand and casts no spells also hears you along a way that a body can pass (open doors, no walls) of at most 50 ft.
- **In a fight.** A creature that noticed you (by sight, hearing, a hit, an alarm or a script) in the last 30 seconds fights. It follows you through a door that closes behind you, and gives up 30 seconds after it noticed you last.
- **Alarms.** A call for help wakes a creature only along an open way of at most 75 ft, and only when that creature sees or hears you itself. A closed door stops an alarm.
- **Doors.** Only a creature that can open doors (the humanoids: orcs, goblins, kobolds, ogres, people, liches) opens one, and only while it fights you or flees. No creature opens a door with a lock or a key, so a prisoner stays in its cell. A creature on a walk of the story still opens the doors on its way.
- **Walls stop blows.** A blow, an arrow, a bolt or a thrown weapon does not pass a wall or a closed door: yours do not, and theirs do not.
- **Melee.** A creature that fights hand to hand walks straight at you, stops when you are in the reach of its weapon, turns to you and attacks at once. In the original game it sidles around you and may swing with its back to you.
- **Groups.** A creature that a talk would make hostile (a guard, a member of a band) joins the fight when it sees you and sees a creature of its group fight you (within 75 ft, checked each 0.5 seconds). Its group is every hostile creature when its talk starts with the attack, else the creatures of its own kind that also talk. A shop keeper, a quest giver or an ally never joins.
- **Spiders.** Giant and large spiders run faster, at the web speeds of AD&D 2nd edition.
- **Paths.** Creatures go around corners, through doorways and up ladders better, slide along walls and walk around furniture.

## Caster AI

In the original game every spellcaster picks from one list that favors light spells and spells on itself, stands while it casts, has few spell points, and rarely attacks. With Caster AI:

- **Its own spells.** Each kind of caster has a list of AD&D 2nd edition spells and a caster level (the table below). A caster has a spell of spell level s from caster level 2 s - 1 on, unless the table says another level.
- **Protections at once.** When the fight starts (the first time it notices you) the caster gets the protections of its list at once, with no cast time and no spell points: a contingency. Dispel Magic takes them away.
- **Spell points.** At least 4 for each caster level. They do not come back during a fight; a fight ends when the caster has not been in a fight for 120 seconds, and a new fight has all its points again.
- **One cast each round.** A choice each 6 seconds, then the cast time of the spell (at most 6 seconds). A hit that hurts the caster while it casts ruins the spell; it tries again 3 seconds later. A caster needs a free line to you: behind a closed door it casts nothing and gets no protections.
- **A sensible choice.** It does not cast a spell that cannot reach you, a missile that a wall or a creature would stop, Burning Hands out of reach, a Fireball with itself or an ally in the blast, Magic Missile against Shield, Hold Person against Free Action, Protection From Evil or a hold, the same Hold Person within 30 seconds of its last one, Slow or Fear on you twice, or a spell that your Minor Globe of Invulnerability stops. Fire spells are less likely against Resist Fire and Protection From Fire. Damage is more likely while you are held, and spells that your mirror images do not fool are more likely while you have them. If your globe stops all its spells, it fights hand to hand.
- **Allies.** Its harmful spells do not act on the creatures of its side, and its missiles fly past them. Fireball and Burning Hands still burn them.
- **Distance.** A caster with spells backs away when you come nearer than 20 ft, walks to you when you are farther than 40 ft, and holds its place between. With no points left it walks up and fights hand to hand. Between two casts it strikes when you are in its reach. It does not back away from you when you are in its reach, and when a wall stops its retreat or you keep up with it, it stands and fights, and steps in to strike when you are a few steps away. Mind flayers always walk at you; beholders float as before.
- **Holds.** A hold that a creature casts on you lasts 10 seconds at most, and no creature holds you again until 12 seconds after a hold ends. Each attack on a held target hits with no roll.
- **Protection From Good.** The evil priestesses (and Thashasa and the avatar of Lolth) protect themselves with the reversed form of Protection From Evil. Against a character of good alignment (Lawful, Neutral or Chaotic Good) it gives -2 to your attack rolls against the caster and +2 to its saves against your spells and attacks. Against a neutral character it does nothing, as in AD&D 2nd edition. Dispel Magic ends it.
- **Spiritual Hammer.** A priestess casts it once on herself, then throws the hammer at you between her casts, at most one throw each 3 seconds.
- **Chill Touch.** A drow mage with you in its reach casts Chill Touch on itself. For its caster level plus 3 rounds, one touch that hits in each round chills: if you fail a save against spells you take 1d4 more damage and lose 1 point of Strength, which comes back after an hour of game time, or all of it when you rest.
- **Mirror Image** on a creature shows as copies of it at its sides (four at most).
- The dragon hatchlings keep the spells of the original game, and the dragon Tamaramagil fights in her own way ([[Encounters]], spoilers).

| Caster | Caster level | Protections at the start of a fight | Spells |
|---|---|---|---|
| Drow mages | 1 to 9 | Shield, Mirror Image, Minor Globe of Invulnerability (from caster level 9) | Magic Missile, Burning Hands (when you are in its reach), Melf's Acid Arrows, Hold Person, Lightning Bolt (from caster level 9), Fireball (from caster level 9), Chill Touch |
| Drow priestesses and priests, priest spirits | 1 to 9 | Protection From Good, Prayer | Spiritual Hammer (on itself, then it throws the hammer), Hold Person, Magical Stone |
| Drow high priestesses (the strongest priestesses) | 8 to 9 | Protection From Good, Prayer | Spiritual Hammer (on itself, then it throws the hammer), Hold Person, Magical Stone, Flame Strike (from caster level 8) |
| Liches | 12 | Stone Skin, Shield, Minor Globe of Invulnerability, Mirror Image | Fireball, Lightning Bolt, Hold Person, Magic Missile, Slow |
| Archmages (the great wizards of the story) | 9 to 18 | Stone Skin, Shield, Minor Globe of Invulnerability, Mirror Image | Fireball, Lightning Bolt, Hold Person, Magic Missile, Melf's Acid Arrows, Slow |
| Other mages (the kobold shaman, human mages, the Mage Spirit) | 1 to 6 | Shield, Mirror Image | Magic Missile, Burning Hands (when you are in its reach), Melf's Acid Arrows, Hold Person, Lightning Bolt |
| Human clerics (then they fight hand to hand) | 1 to 9 | Bless | Hold Person, Cure Light Wounds (on itself below half of its hit points), Cure Serious Wounds (on itself below half of its hit points) |
| Mind flayers (they walk at you and touch, 2d4) | 8 | none | Mind Blast (a power: no spell points, every 18 seconds), Hold Person |
| Beholders (their eye rays as spells) | 8 to 12 | none | Slow, Fear, Hold Person, Magic Missile, Lightning Bolt |
| A drow who is both a mage and a priestess | 7 | Shield, Mirror Image, Protection From Good | Magic Missile, Melf's Acid Arrows, Hold Person, Spiritual Hammer (on itself, then it throws the hammer), Lightning Bolt, Cure Light Wounds (on itself below half of its hit points) |
| An avatar of a goddess (she fights hand to hand) | 16 | Stone Skin, Minor Globe of Invulnerability, Protection From Good | Hold Person, Flame Strike, Lightning Bolt, Slow |

### Spells that only creatures cast

- **Flame Strike** (priest spell of level 5, cast time 8 seconds; a creature casts it in 6): a column of fire on you, 6d8 fire damage, a save for half. Resist Fire halves it, Protection From Fire takes it from its pool, and the fire protection of items works as against any fire.
- **Mind Blast** (the mind flayers): a cone 60 ft long and about 21 degrees to each side. Each creature of the other side in it saves against wands at -4 or is stunned for 3d4 seconds, as held. Free Action does not prevent it, a Potion of Freedom ends it, and Protection From Evil gives +2 to the save. It is a power, not a spell: no points, once each 18 seconds, and the Minor Globe of Invulnerability does not stop it.

Where these numbers come from: [[Sources]].

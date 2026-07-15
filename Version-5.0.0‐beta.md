```diff
! (!) New Feature
! [R] Rework
+ [+] Buff
~ [/] Sidegrade
- [-] Nerf
~ [=] Equivalence
~ [$] Aesthetic
~ (*) Bugfix
# Note
```
## Special thanks to Buster and Anushu for their work on DX.

# HOW TO PLAY
- Typos fixed
- Unit Creation and Advancement guide added
- Keywords section added


# NEW RULES
- Dismounting rules added
- Range and AOE separated


# NEW FEATURES
- Character Lookup page added
  - credit to Panda on designing the first one for BRev, the design is taken from his
- Learned Abilities, Class Abilities, and Lineages separated to their own pages
- Armor and Accessories separated to their own pages


# PLAYER UNITS
- School-segmented spell slots deprecated
> most of us play without it at this point, it's about time the old gameplay system gets left behind

- Linear Wt sheet deprecated
> i'll still make the one for fable, but i don't feel like supporting it at base anymore

- Hit and Crit formulas updated
```
  - Phys Hit: Dex*1.5 + Lck*0.5
  - Mag Hit:  Dex*0.5 + Lck*1.5
  - Crit:     Dex*0.8 + Lck*0.1
```

- Base Combat Art slots raised to 4
> more slots give you more to do with them

- Max Stat Growth set to 100%
> most people i have seen let it go to 100 anyways, so same deal with standardizing spell slot stuff

- Status Lookup and Proc Calculator added
> just a little more convenience for you all

- Con can be affected by weapons and accessories
> this is another thing that needed me to change a bunch of formulas on the sheet

- Armor slot added

- Weapon/Armor/Accessory activation buttons added

- Flex CA/Ability slots added

- Standard Base HP increased

- Base HP Growth is now multiplied by 1.25* when calculating modified growths

- Several other formulaic changes under the hood for stability/future-proofing


# SKILLS
## Weapons
```diff
+ [+] Gains a combat art of choice at S
```

## Magic
```diff
+ [+] Gains a combat art of choice at A
```

## Transform
```diff
~ (*) No longer refers to Stake Your Claim, an ability that does not exist
! [R] Hidden Arsenal and Stake Your Pride now made mutually exclusive
# will be elaborated on later, but now they're essentially upgrades to Natural Branch
+ [+] Gains a combat art of choice at S
```

## (NEW!!) Stones
```diff
! (!) Officially added to SP- Credit to GSM and Casey for their initial iteration
# these patch notes will be comparing them to their iterations in Coalition/Pact
! (!!!) Faekin, Constructkin, and Monsterkin added
! [R] Dragonkin/Beastkin abilities removed, and Dragon of Hope/Power/Wisdom and Fleetfoot/Trickster/Warpath Beast no longer learnable normally; instead, units may choose a Stone Lineage at E+, which increases in level at C+, A+, and S+
+ [+] Given a free learned ability at C
+ [+] Given a free Combat Art at C+, A, and S
+ [+] Stone Artifice given for free at B
! [R] Determined Ingenuity and Mystic Armory now made mutually exclusive, and learned automatically at B+
```

## Tactics
```diff
+ [+] Formation Planning moved to D+ rank
! (!) Terrain Study added at B rank
! (!) Weapon Study added at A+ rank
~ [=] Advanced Techniques moved to S rank
```

## First Aid
```diff
~ [=] Bedside Care allows unit to perform on 2 allies, but HP gain reduced
~ [=] Triage Artist allows unit to perform on 3 allies, but HP gain reduced
~ [=] Triage Savant allows unit to perform on 4 allies, but HP gain reduced
- [-] Triage Specialist now specifies that Revived allies are still considered Wounded until given Bedside Care
~ [=] Advanced Triage allows unit to perform on 5 allies, but HP gain reduced
```

## Survival
```diff
- [-] Savvy Crafter and Master Crafter now specify crafting with Smithing
+ [+] As compensation, Master Crafter now yields 2x items when crafting with other life skills
```

## Smithing
```diff
+ [+] Armor can now be custom forged in Hit & Avo
```


# ABILITIES
## Sword
```diff
~ (*) Patience fixed; was not giving stat boosts
- [-] Lightspeed Blade defense piercing: 50% → 33%
```

## Axe
```diff
+ [+] Heavy Specialist stat bonuses: AS +5 → AS +5, Hit/Avo/Dodge +25
Brutal Strike
+ [+] Now gives bonuses when initiating combat instead of needing advantage, and has the blow clause
# it can still be activated via being berserked
+ [+] Debuffs given to foe: Prt/Rsl -5 → Prt/Rsl -7, Mov -4, shove up to 2 spaces in any direction
```

## Knife
> Had an epiphany one night where i was like "Wow. I really don't like a lot of the SP knife abilities." So it's time to tweak them! Adds more extra attack and debuff synergies, since hitman and ninja play into those a bit more now.
```diff
It's a Living 
+ [+] moved to D rank
+ [+] EXP/SXP gain: 5 SXP → 10 EXP/SXP

Cloak and Dagger
+ [+] Moved to C rank
- [-] Atk +5, Crit/Avo +20 → Atk +4, Crit/Avo +15

+ [+] Deflecting Volley now grants Avo/Dodge +15

Easy Mark
- [-] Moved to C rank
+ [+] Atk +3 → Atk +4, Hit +20

+ [+] Eye for an Eye now adds unit's current debuffs/negative statuses to their attacks

Mug
+ [+] Moved to C rank
+ [+] AS -5 → AS -5, Hit -15

Precise Cut
- [-] Removed

Distraction
+ [+] Moved to B rank
! [R] Now debuffs foe whenever unit avoids an attack

Lightweight
+ [+] Spd +3 → Spd +5
~ [/] Now requires unit's combined inventory weight to not exceed unit's Con, rather than having a strict inventory limit

Silencer
~ [/] Range limit replaced by not allowing unit to use range bonuses

Sly Maneuver
- [-] Moved to B rank
- [-] Free attack removed
+ [+] grants stat bonuses when inventory changes
+ [+] Now grants extra attack at the end of next combat when weapon enters inventory at 33% damage
# whatthefuckwasieventhinking.gif
# Hopefully this new rework should keep it worthwhile now

A Thousand Cuts
! [R] Fully reworked, now makes extra attacks brave while reducing damage of both to 75% of what they would be normally

! [R] Lethality reworked

! (!) Mirage Point added
```

## Fan
```diff
+ [+] Steady Advance now grants Avo
+ [+] Biting Back Atk scaling increased, and now scales Avo/Dodge as well
+ [+] Got the Guts HP threshold: 50% → 33%
```

## Whip
```diff
~ [/] Neutralize penalties: Atk -3 → Atk/Prt/Rsl/AS -2
+ [+] Tough Love damage to allies: 25% → 10%

Wicked Blow
+ [+] Stat bonus: Atk/Prt/Rsl +5 → Atk/Prt/Rsl/AS +6
+ [+] Now strikes first when foe has a debuff/negative status
+ [+] Blow clause added- lasts until the end of next turn if unit defeats foe

- [-] Finisher removed
# didn't really like it that much
+ [+] Bane extra attack damage: 50% → 100%
! (!) Outbreak added
! [R] Sow Discord effect reworked
```

## Baton
> time for your regularly scheduled baton changes!
```diff
- [-] Rainbow World removed
+ [+] Radiant Cheer buffed slightly
+ [+] Rousing Form adjusted and buffed
# grants allies more stats, and grants the user a lot more stats
! [R] Blue Skies reworked
# now uses ally stats rather than foe stats, playing more into baton's niche of chillin out with your homies.
! (!) Reactive Reach added
! [R] Baton Pass reworked
# now lets you copy the action type of a nearby ally
```

## Anima
```diff
~ (*) Anima Boost fixed; was not giving all of its stat buffs
+ [+] Biased Cognition now grants Avo/Dodge as well
! (!) Meteor Light added
# hi semily.
```

## Light
```diff
+ [+] Proof of Piety adjusted and buffed
```

## Dark
```diff
~ [=] Extinguisher moved to A rank and adjusted
~ [=] Drain Essence moved to S rank and adjusted
```

## Armor
```diff
- [-] Overpower/+ weight activation threshold: 10 → 15 
# since you can have more things on you at once, your equipment load needs to be heavier
~ [/] Bull Rush no longer requires Armor, but effect nerfed
```

## Riding
```diff
+ [+] Verdant Wind stat gain: Atk/AS +5 per ally for self, Atk/AS +5 to ally → Atk/AS +5 and Hit/Crit/Avo/Dodge +10 per ally for self, Atk/AS +10 and Hit/Crit/Avo/Dodge +20 to ally
```

## Flying
```diff
- [-] Aerobatics Avo/Dodge gain: +20 → +15
# calm down. this just slows down the scaling at the extremes.
~ (*) Meteor Dive fixed; was not giving any stat buffs
```

## Transform
```diff
+ [+] Hidden Arsenal now grants two more Natural Branch weapon types
+ [+] Stake Your Pride now grants stat boosts when equipped, and allows the Natural Branch weapon to grant Laguz Gauge
# now you have a bit more of a choice of whether you want to branch (heh) out into other weapon types or focus on the one
+ [+] Laguz Effect Null → Soan's Shield buffed
+ [+] Stampede no longer requires transforming, and has a similar clause to Blow abilities
# moving in a straight line is a rough condition, so now you don't have to wait to be transformed too. and now it also supports you if you're going on a rampage! bull barbarians about to go crazy
- [-] Clan's Prime nerfed, but level requirement removed
# another hidden warcrime pointed out by gizmo
+ [+] Beast Boost buffed
- [-] Laguz Movement +1 removed
# wholly obsoleted by Laguz Adept, which can be taken at level 1 with the same class point cost and a lower skill requirement, alongside being stronger.
```

## Stone
```diff
+ [+] Stone Preservation now guarantees durability preservation when spending more than one
! (!) Spectral Wings, Pack Tactics, Twinkle Toes, Genetic Algorithm, and Terrify added at D rank
~ [/] Arcane Titan now increases Prt/Rsl instead of Atk
! (!) Lucky Blow added at C rank
- [-] Stonebound Rage moved to C rank
! (!) Arcanabane and Armorbane added at C rank
- [-] Monsterbane made exclusive to Monsterkin
+ [+] Audacious/Furtive Blessing → Audacious/Furtive Force buffed
+ [+] Wish of Preservation buffed
! (!) Dragonskin, Glare, Charming Gaze, Durable Frame, and Blight Strike added at B rank
~ [/] Mystic Armory grants 3 weapons for Ancient Power and replaces Ancient Power, but only allows unit to use Combat Arts of that type with Stones
+ [+] Artificed Zenith moved to A rank
+ [+] Bared Fangs damage bonus: 150% → 200%
+ [+] Gem of Temperance folded into Gem of Fortitude
+ [+] Gem of Justice buffed
+ [+] Gem of Prudence buffed
! (!) Gem of Vainglory, Gem of Fury, Gem of Delusion, Gem of Modification, and Gem of Terror added at A rank
! (!) Beacon of Hope reimplemented and reworked
# now works similar to Martial Artist and DX's Priest
! (!) Overwhelming and Power Spot added at A rank
! (!) Swift Steps, Spirit of Deceit, and Pack Leader added at A rank
! (!) Deification, Feywild, and Shadowmoor added at A rank
! (!) Synchronize, Self-Forge, and Prism added at A rank
! (!) Shapeshift, Corruption, and Fade to Black added at A rank
+ [+] Transformed Apotheosis buffed
! (!) Named Command, Echo System, and Shadow Tag added at S rank
```

## Leadership
```diff
+ [+] Forceful Command buffed- now can reduce incoming damage
! (!) Tyrannical Reign added
# this is the start of adding 2 S rank abilities to every life skill
```

## Tactics
```diff
+ [+] Committed Strike Atk: 3 → 5
+ [+] Ignis buffed- can proc on any attack
# i don't know why it was restricted to standard attacks for so long here
! [R] Quick Redesign moved to B rank and reworked
+ [+] Mastermind and Paragon moved to A rank
! (!) Master-Class Maneuver added
+ [+] Schemer's Guile buffed
```

## Survival
```diff
! (!) Mega Munitions added
```

## Mercantile
```diff
! (!) Power of Money lets you spend multiple gems to gain up to Atk/Prt/Rsl +30
! (!) Robber Baron added
+ [+] Convoy Access buffed
```

## Smithing
```diff
! (!) Ultraboost added
+ [+] Quick Fix buffed
```

## Spellcraft
```diff
- [-] Essence Focus abilities and Arcane Aura now exclude prepared spells
+ [+] Residual Mana bonus: Atk +5, Hit +20 → Atk +7, Hit +25
+ [+] Arcane Aura now grants Strength
! (!) Metamagic added
```


# CLASSES
## Universal
```diff
+ [+] Foot Movement +1 and Lucky Seven moved to Level 10, 1 pt
# they aren't good, so may as well make them cheap as hell
~ [=] Weapon Expert moved to Level 40, 4 pts

Hobbyist line
! [R] Master of Arms expanded into a full classline
- [-] Master of Arms now requires 4 Weapons A+
```

## Swords
```diff
+ [+] Myrmidon line now explicitly has better terrain movement
# i, personally, would have ruled that trueblade and yasha had better terrain movement before, so now i'm codifying it into the ability
+ [+] Vanguard and Radiant now have their Second Wind HP restore over time
- [-] Spellsword line debuff given turn limit, and does not activate against unit that inflicted them
```

## Axes
```diff
Brigand line
+ [+] Crit scaling increased
+ [+] May now Canter after landing a critical hit
+ [+] Ravager and Ogre have Critical Multiplier +1x

+ [+] Fighter line now gives Atk and Hit bonuses when using Combat Arts
# these two were falling behind a bit, so now they've got a little more

Barbarian line
+ [+] Now gains stat bonuses just when initiating combat, rather than needing to give advantage on rolls
+ [+] Witch Doctor can choose their target while Berserked
~ [/] Terror acts normally when under effects that affect their allegiance, rather than being immune
```

## Knives
```diff
Hitman line
+ [+] Hit/Crit scaling increased
+ [+] Now can give up debuffs for more Atk, Spd, and Crit

+ [+] Ninja line extra attack damage scaling increased
```

## Brawling
```diff
+ [+] Martial Artist line's HP cost reduction on Combat Arts moved earlier and given increasing benefits at later tiers

Monk line
+ [+] Recovery boost scaling and base value increased
! [R] Now requires HP recovery to be redirected from themselves to heal an ally, but can heal allies for more
+ [+] Higher tiers allow unit to heal more allies in a larger range

+ [+] Higher level Boxer line grants unit an additional follow-up attack when 12 AS faster than the foe
```

## Fans
```diff
+ [+] Higher level Way of Fire allows unit to use Fan combat arts with Spells and Spell combat arts with Fans
# now it has a bit more of a connection to the rest of the weapon type
```

## Whips
```diff
Fixer line
- [-] Debuff extension reduced, and debuff multiplier removed
+ [+] Now adds an additional scaling Hit/Crit/Avo/Dodge 
+ [+] Passive damage added to Fixer and adjusted

+ [+] Gymnast line can move and gains Canter after avoiding attacks
~ [$] Big Shot renamed to Debutante

- [-] Mastermind now has a maximum range
```

## Batons
```diff
! [R] Ensign line effect reworked
# gives you a flat boost, and has you choose specific allies; now also lets those allies act as if they are close to you; and even gives adjacent allies your parasol effects

! [R] Painter line completely overhauled; now based around buffs/debuffs and giving/removing elemental weaknesses

! [R] Cheerer line overhauled; now grants the Dual Strike/Guard system

+ [+] Pawn line given Gambit Range/AOE scaling
```

## Magic
```diff
+ [+] Classes that grant spell uses grant more
# Mage line, Forcewielder & Blademancer, Pupil line, Cleric line, Cardinal & Augur, Shaman line, Acolyte line
+ [+] Magic Range +1 cost: 4 pts → 3 pts
```

## Anima
```diff
+ [+] Mage line grants more uses to the chosen spell, and reduces spell combat art uses earlier

Pupil line
- [-] Buff multiplier removed
- [-] Support spell use increases removed
+ [+] Can add element and spell effect to attacks earlier
+ [+] Allows unit to treat elements as each other at higher tiers
+ [+] Grants extra spell uses along element lines

~ [$] Fledgling's Flora renamed to Dryad's Branch
+ [+] Dryad line given terrain for Neutral Anima
```

## Dark
```diff
- [-] Acolyte line debuff scaling decreased
```

## Movement
```diff
+ [+] Tier 4 requirement reduced to S rank
```

## Armor
```diff
+ [+] Wary Fighter requirement reduced to A rank
+ [+] Analytic cost reduced to 2pts
+ [+] Great Shield requirement reduced to S rank
```

## Riding
```diff
+ [+] Outrider buffed
+ [+] Blazing Gallop requirement reduced to S rank and buffed
```

## Flying
```diff
+ [+] Galeforce requirement reduced to S rank
```

## Stones
```diff
+ [+] Integrated line's HP scaling increased
+ [+] Reactive line's Def/Res scaling increased
- [-] Bane abilities moved to level 20 and 2 points as class options
- [-] Determined Ingenuity removed as a class option
- [-] Transformed Apotheosis removed as a class option
+ [+] Full Burst added as a class option
```

## Perform
```diff
- [-] Later tiers cost increased, now matching other class lines
```

## Tactics
```diff
Roamer Line
+ [+] Longstrider effect moved up 1 rank
+ [+] Mapper grants Mystic Resistance effect
+ [+] Navigator grants an extra Movement Art and grants Longstrider to allies
+ [+] Wayfarer grants Mystic Resistance to allies
```

## First Aid
```diff
+ [+] Nurse line grants more stats on healing
```

## Brewing
```diff
+ [+] Brewer line HP scaling increased
```

## Mercantile
```diff
~ [/] Adjusted wording on higher tiers of Trader line wrt Convoy Access effects

Gambler line
+ [+] Gold gain added to tier 1 and increased per proc
- [-] Gold gain may only succeed once per turn, but can still activate multiple times until it does
# Went to the cheater to ask how to fix the slot machine
```

## Smithing
```diff
+ [+] Smith tier 1 gets Quick Fix
~ [/] Adjusted wording on higher tiers of Smith line wrt Quick Fix effects
```

## Spellcraft
```diff
+ [+] Student line grants bonuses when using Tomes
# more on Tomes later
```


# LINEAGES
## Aquatic Laguz
```diff
+ [+] Terrain penalties while transformed removed
- [-] Stat bonuses slightly reduced
```

## Branded
```diff
! (!) Officially codified
# people like them!
```

## Stonekin
```diff
! (!) Adds higher tiers
```

## Dragonkin
```diff
- [-] Given Thunder weakness

Dragon of Hope
- [-] % chance to heal reduced
- [-] Lower tiers require initiation to activate
+ [+] All tiers have no-condition healing
+ [+] Higher tiers can heal more allies

Dragon of Power
- [-] Scales slower, and Effective Damage reduced

Dragon of Wisdom
~ [=] Now grants flat durability reduction, and other effects are more flexible
```

## Beastkin
```diff
- [-] Fire weakness added

Fleetfoot Beast
~ [=] Now grants flat Canter with scaling minimum Canter range
+ [+] Now grants Mov scaling
+ [+] Highest tier grants more follow-ups based on difference between Mov stats

Trickster Beast
~ [=] Scales slower, but higher tiers more effective
~ [$] Highest tier renamed to Esoteric Beast

Warpath Beast
~ [=] Starts weaker, but higher tiers more effective
```

## (NEW!) Faekin
```diff
Angelic Kin
! (!) Added
# Stone effects activate anti-Dark element effects

Woodland Kin
! (!) Added
# Stone effects put down natural terrain

Shade Kin
! (!) Added
# Slap a seal on someone
```

## (NEW!) Constructkin
```diff
Iron-Forged
! (!) Added
# Enhance your Stones with your weapons

Stone-Forged
! (!) Added
# Put yourself together for some more defenses

Gem-Forged
! (!) Added
# Become an element
```

## (NEW!) Monsterkin
```diff
Shifting One
! (!) Added
# get a laguz weapon, and copy stats of your allies

Infernal One
! (!) Added
# Stone effects activate anti-Light effects

Undead One
! (!) Added
# Allows unit to go under 0 HP and still survive
```

## Marked
```diff
! (!) Added
# Branded for Stone units!
```


# WEAPONS
## General
```diff
~ [$] Wordings on several weapons made more consistent with other parts of the sheet
```

## Elemental Swords/Lances/Axes/Blades
```diff
+ [+] Earth weapons given explicit effectiveness against Insects
~ [/] Earth weapons+ give Con instead of Mag
- [-] Explicit effectiveness against mount types removed
```

## Reavers & Gem Fan/Whip/Baton
```diff
! [R] Now give conditional Atk/Prt/Rsl and Hit/Avo instead of advantage/disadvantage
```

## C Rank Magic Bow/Knife/Gauntlets/Fan/Whip
```diff
+ [+] Can now be used as a spell of an Anima element when upgraded
```

## Sword
```diff
+ [+] Practice Katana/+ Spd bonus: +3/+5 → +4/+7
+ [+] Elemental Blades+ stat bonuses: +5 → +7
```

## Lance
```diff
+ [+] Guard Naginata/+ Def/Res bonuses: +3/+5 → +4/+6
+ [+] Longspear now forgeable from Short Spear
+ [+] Bold Naginata/+ Mt buffed
```

## Axe
```diff
+ [+] Swordslayer/+ conditional Hit/Avo bonus: +30/+50 → +50/+75
```

## Knife
```diff
+ [+] Magemasher/+ Res bonuses: +4/+7 → +5/+8
! (!) Tantō and Kanzashi added at A rank
```

## Fan
```diff
- [-] All Drill Wt slightly increased
~ [R] Yomi deals damage, and effect adjusted to compensate
+ [+] Shimmering Fan/+ conditional Hit/Avo bonus: +20/+40 → +50
! (!) Neko-te Tessen added at A rank
```

## Whip
```diff
+ [+] Biting/Sapping/Crushing/Enfeebling Whips effects buffed
+ [+] Dousing Whip/+ conditional Hit/Avo bonus: +20/+40 → +50
- [-] Rosebloom effect nerfed
# maybe infinite immobilization is a little silly
+ [+] Gespenst effect buffed
```

## Baton
```diff
+ [+] Remarkable Baton/+ uses increased

Flags
! [R] Secondary effect changed

! (!) Razor-Wing Flag and Faerie Flag added

Parasols
! [R] Secondary effect changed
# all numbers on them are generally scaled up

! (!) Ward Parasol added
```

## Tomes
```diff
! (!) Uses split between Tome Uses and Natural Uses
# this lets spellcrafted tomes have more use, which lets spellcrafting tomes have more worth
```

## Fire
```diff
~ [$] Spell names rearranged: Fire → Combust → Eruption → Bolganone → Ragnarok
! (!) Epicenter replaced with Temper Flare
Tiamat
+ [+] Mt increased drastically 
- [-] Crit reduced
- [-] No longer strikes multiple times
+ [+] Adds extra AOE damage
# before it was, uh. You know.
```

## Thunder
```diff
~ [$] Spell names rearranged: Thunder → Storm → Blue Bolt → Thoron → Mjölnir
+ [+] Voltorn effect buffed
```

## Wind
```diff
~ [$] Spell names rearranged: Wind → Tempest → Whirlwind → Tornado → Hræsvelgr
```

## Ice
```diff
~ [$] Spell names rearranged: Ice → Glaciate → Blizzard → Snowscape → Fimbulvetr
+ [+] Boreas effect buffed
```

## Earth
```diff
~ [$] Spell names rearranged: Quake → Spire → Earthshatter → Gaia → Gnipahellir
+ [+] Zagan effect buffed
Sinkhole
+ [+] Moved to B rank
+ [+] Natural uses increased
Rototiller
- [-] Moved to A rank
- [-] AOE reduced to 2
- [-] Natural uses reduced
```

## Neutral
```diff
+ [+] Ulysses uses and effect buffed
+ [+] Unlock uses buffed
```

## Light
```diff
+ [+] Sunrise Palm Def/Res boost: +4 → +5
- [-] Lay on Hands uses and effect nerfed
# less uses are gained from use up abilities
+ [+] Hammerne effect buffed
```

## Dark
```diff
+ [+] Crematorium ally damage: 50% → 33%
+ [+] Haures Mt and Crit buffed
+ [+] Quietus Doom damage: 30 → 45
```

## Hybrid
```diff
! (!) Imperial Iceberg replaced with Justice Blizzard
~ [=] Starlight now specifies prepared spells
```

## Laguz
```diff
+ [+] Galdr of Bliss effect buffed
+ [+] Galdr of Sorrow effect buffed
+ [+] Galdr of Valor effect buffed
+ [+] Galdr of Release effect buffed
```

## (NEW!) Stones
```diff
~ [=] Dragonstone/Beaststone and Leviathanstone/Beastrune Mt/Hit/Crit/Wt normalized
! (!) Faestone/Constructstone/Monsterstone and Seeliestone/Golemstone/Monsterrune added
# Almost every stone given an effect buff
- [-] Clipstone effect nerfed; Clipstone+ unchanged
~ [/] Slayerstone made effective against Stonekin
- [-] Divinestone/Fellstone monster effectiveness removed
! [R] Divinestone/Fellstone effect reworked
+ [+] Ministone/+ Mov penalty removed
```

## Gambits
```diff
+ [+] All uses increased by 1
+ [+] Aerial Lure, Hoplite Advance, Linked Horses, Battleground Café, Absolute Defense, Mad Melee, Noxious Bomb, Sonorous Magic, and Flash-Fire Volley effect buffed
```

## Unarmed Attacks
```diff
+ [+] Unarmed Potential/Soul lines effects buffed
+ [+] Unarmed Remedy line changed to Aid healing type
```


# ARMOR
## General
```diff
! [R] Scaling adjusted
# now have 6 tiers each, similar to standard weapons
# Tower Shield & Armor accessories now share armor rank requirements
# Stat & effect adjustments made to each kind of armor accessory
```

## Headwear
```diff
! (!) Circlets added
# gives less prt/rsl than helmets, but increases Hit and unit's min hit rate
```

## Plate
```diff
+ [+] Price reduced
! (!) Vests added
# gives less prt/rsl than plates, but increases Avo and foe's follow-up threshold
```

## Channel
```diff
~ [/] Channel Land line Prt/Rsl reduced, but grants Con
```

# ACCESSORIES
## Magicite
```diff
! [R] Now add element to an unelemented attack
# I think some people were treating this like fact already, and it's cool
~ [/] Soil Magicite line negative Wt moved into Con bonus
```

## Ring
```diffs
! (!) Dodge Ring added
# yeah. it's dogshit. what of it?
! (!) Body Ring and Hardy Bands added
# rings that give passive Con
! (!) Rainbow Ring and Moonstone Ring added
# ring for an omniboost
```

## Books
```diff
+ [+] Prices reduced
! [R] Grimoires now allow unit to equip a spell of the matching element as a Natural Weapon
```

## (NEW!) Stones
```diff
~ [=] Dragonstone/Beaststone and Leviathanstone/Beastrune Mt/Hit/Crit/Wt normalized
! (!) Faestone/Constructstone/Monsterstone and Seeliestone/Golemstone/Monsterrune added
# Almost every stone given an effect buff
- [-] Clipstone effect nerfed; Clipstone+ unchanged
~ [/] Slayerstone made effective against Stonekin
- [-] Divinestone/Fellstone monster effectiveness removed
! [R] Divinestone/Fellstone effect reworked
+ [+] Ministone/+ Mov penalty removed
```

## Boots
```diff
+ [+] SXP restriction: not Armored, Mounted, Flying, or Transformed → not Armored or Mounted
+ [+] Heavy Boots now gives immunity to any status that restricts actions
```

## Skills
```diff
~ [/] Gembound Necklace material: Demonite → Deific Alloy
# i was changing the icon and i didn't want to make a demonite version of the new mercantile icon. lol
```


# COMBAT ARTS
> Assume that most combat arts were given stat buffs. Stat nerfs will be noted, however.
## Swords
```diff
C Rank
- [-] Finesse Blade costs more uses
+ [+] Sword Dance moved to C
- [-] Reckless Charge removed

A Rank
+ [+] Frostcalibur always strikes twice
- [-] Ground Beat nerfed
+ [+] Hexblade effect buffed
+ [+] Mist Finer moved to A
! (!) Mordschlag added
# welcome back! debuffs foe when doing effective damage
! [R] Tigerstance → White Tiger and reworked
# now deals light magic damage, and can scale its damage over time
# also hi bai hu!

S Rank
- [-] Astral Blade nerfed
! [R] Scarlet Moon reworked
# no longer deals extra crit damage at base, but scales crit multiplier over time. also deals neutral anima magic damage
! (!) Starfall Rondo added

OV Arts
! [R] Afterglow Smasher replaced with Million Flash
# deals 6 attacks, but not effective against mounted foes. deals mag finesse damage. inflicts crit mult down, but deals aoe on critical hits
+ [+] Sword of Valor buffed
! [R] Joker Trick stats rebalanced and effect nerfed
! (!) Phantom Resonance added
# another ranged magic art that gains the Falling Star effect against magic foes. also takes power from nearby magic allies.
```

## Lances
```diff
C Rank
~~~
Accelerating Jab
+ [+] Withdrawal Strike combined into this Combat Art
+ [+] Moved to C
+ [+] Effect buffed
~~~
! (!) Arvess and Corrupted Spears added
# different kinds of ranged combat arts
~ [/] Spiral Skewer made Neutral Anima and TRUE damage type
- [-] Vengeance removed

A Rank
! (!) Frozen Lance and Dragonhaze combined into Azure Dragon and given a new effect
! (!) Brightsplitter and Pincushion added
- [-] Sunlight Spear removed

S Rank
! (!) Pressure Pointer and Violence Machine added
- [-] Rend Heaven removed

OV Arts
+ [+] Blackout Eclipse stats and effect buffed
+ [+] Heaven or Hell stats and effect buffed
! (!) Supreme Battalion added
! [R] Valkyrie's Ascencion → New Moon Lotus reworked

```

## Axes
```diff
Auto
- [-] Smash Hit/Crit nerfed
- [-] Helm Splitter Mt nerfed

C Rank
- [-] Aqua Impact removed
+ [+] Armored Strike moved to C and effect buffed
~ [/] Great Divide → Berg Break made an Ice magic attack, and stats adjusted
! (!) Soul Buster added

A Rank
+ [+] Exhaustive Strike effect buffed
~ [=] Energy Destruction effect adjusted
+ [+] Lightning Axe effect buffed
+ [+] Sickle Moon effect buffed
~~~
Lava Axe → Stone Axe
~ [/] Changed to Earth damage and Flip damage type; stats adjusted
- [-] Moved to A
+ [+] Creates Stone Shards terrain
~~~

S Rank
+ [+] Burning Blood effect buffed
! (!) Mind Breaker added

OV Arts
+ [+] Hatchet Man stats buffed
+ [+] Vesuvius now gains Might on every use
! (!) Tidal Break and Crown of Madness added
! [R] Hell Wheel moved to Hybrid
```

## Bows
```diff
Auto
+ [+] Take Aim now grants Range

C Rank
~ [/] Aurora Bolt now deals Light damage
~ [/] Spirit Slayer changed to Neutral Anima magic damage
+ [+] Trick Shot now can apply multiple effects

A Rank
- [-] Encloser removed
! [+] Ghost Sniper added
+ [+] Red Hot Blaze effect buffed
~~~
Metal Blast
~ [/] Changed to Earth damage and Flip damage type
+ [+] Effect buffed
~~~

S Rank
+ [+] Hunter's Volley effect buffed
! [R] Sacred Cannon moved to S and stats rebalanced
+ [+] Sherwood Shadow can now steal on KO
~~~
Marauder's Cannon
+ [+] AOE increased
+ [+] Now sets Smoke terrain
~~~

OV Arts
! (!) Astra Storm added
! [R] Fallen Star replaced with Frontier Legend
! (!) Maximum Draw added
+ [+] Meteorain effect buffed
```

## Knives
```diff
C Rank
+ [+] Fake Out effect buffed
+ [+] Hail Mary moved to C
~ [/] Particle Sword changed to magic damage
! (!) Gemini Loop added

A Rank
- [-] Null Slash and Triple Strike removed
~ [/] Alpha Blade moved to A and stats rebalanced
+ [+] Bane of Whispers moved to A
! [R] Blue Days Pierce moved to A and reworked
+ [+] Carmilla moved to A
! [/] Parasite → Magpie moved to A and effect buffed
! [R] Shine Lunge and Dark Flourish combined into Shadowflash

S Rank
! [R] Cross Impact moved to S and reworked
+ [+] Moonlit Hunter effect buffed
! (!) Engrave and Napalm Knife added
~~~
Shadow Art
- [-] Moved to S
~ [/] Now deals magic damage
+ [+] Effect buffed
~~~

OV Arts
! (!) Supersonic Shakedown added
~ [R] Reach the Abyss reworked
~ [R] Blade Drive → Zansei Rouga reworked
! (!) Deadly Divide added
```

## Brawling
```diff
C Rank
~ [/] Scholar Blaster changed to Light magic damage

A Rank
- [-] Pile Bunker removed
! (!) Scattered Frost added
~~~
Mighty Blow
~ [/] Now deals magic damage
+ [+] Effect buffed
~~~

S Rank
+ [+] Megaton Slam changed to Earth damage and effect buffed
! (!) Turn-Around Punch added

OV Arts
! [R] Eviscerate moved to Stones
! [R] Vulcan Blast → Pale Rider effect reworked
! (!) Eternal Burst added
! (!) Gigaton Gunner added
! [R] Orichalcum Crash effect reworked
```

## Fans
```diff
Auto
! [R] Reprisal Step reworked

C Rank
- [-] Shadow Parade removed
~ [/] Night Raid changed to Dark magic damage

A Rank
- [-] Swallowtail removed
+ [+] Flower Step smash damage: 5 → 20% Max
~ [/] Double Wind changed to Wind Mag Finesse damage
~ [/] Mirage Ray light damage removed, and changed to Mag Miracle damage
~ [/] Wild Festival folded into Scarlet Flamenco, but Scarlet Flamenco uses increased

S Rank
~ [/] Bleeding Petals changed to Earth damage
+ [+] Blossom Dance damage: 50% → 66%

OV Arts
- [-] Golden Dragon and Void Circle removed
~ [$] Sapphire Dance renamed to Sapphire Wave
! (!) Grazioso Zephyr added
! (!) Heliodor Passion added
! [R] Jet-Black Arabesque → Prominence Revolt effect reworked
```

## Whips
```diff
C Rank
- [-] Schadenfreude removed
! (!) Disruptive Wave added
+ [+] Livewire effect buffed
+ [+] Serpent's Bite moved to C tier and effect buffed
~~~
Storm Spin
~ [/] Made Wind elemented and Finesse
+ [+] Effect buffed
~~~

A Rank
- [-] Pandemic removed
+ [+] Destruction Barrage moved to A tier and effect buffed
! (!) Gamma Blast added
~ [/] Necktie effect adjusted
~ [/] Starstrike effect and stats adjusted
~~~
Heat Haze
- [-] Moved to A rank
~ [/] Changed to Fire element and magic damage
! [R] Effect reworked
~~~

S Rank
+ [+] Cruel Punishment moved to A rank and effect reworked
~ [/] Hypnowhip changed to magic and High Mag, and stats adjusted
+ [+] Sadistic Spikes changed to Earth element, and effect buffed
~~~
Path of Thorns
- [-] Moved to S rank
+ [+] Effect buffed
~~~

OV Arts
! (!) Frusta Dominazione added
! [R] Aetheryte Requiescat range and effect reworked
! [R] Silver Gospel range and effect reworked
! (!) Malice Nest added
```

## Batons
```diff
Auto
+ [+] Charge Mov bonus and AOE range increased

C Rank
- [-] Vulture Seize removed
+ [+] Chroma Splatter now affects all allies within range
+ [+] Fleur Twirl now affects all allies within range
+ [+] Jammerjab now grants an extra attack when used with Flags
! (!) Material Whirl added

A Rank
- [-] Hawk Baker and Bubble Blower removed
+ [+] Calamity King moved to A rank
! (!) Freehand added
+ [+] Ice Sprinkle now affects all allies within AOE +1
! (!) Jet-Black Flash added
+ [+] Sand Geyser effect changed to Parasols and buffed

S Rank
- [-] Vocalith removed
- [-] Home Run Spirit moved to S rank and uses nerfed
+ [+] Windmill Strike given an effect with Flags
~~~
Smoke and Mirrors
+ [+] Moved to S rank
- [-] Elements removed
+ [+] Changed to High Mag
~~~
Storm Barrel
+ [+] Moved to S rank
- [-] Second hit and bonuses removed
+ [+] Parasol effect buffed- can be used while countering, and grants bonus counter range
~~~

OV Arts
! (!) Grand Protection added
+ [+] Ruptured Heaven → Impressionism effect moved to Brushes and buffed
! (!) Voix Forte added
! (!) Wicked King's March added
```

## Laguz
```diff
Auto
+ [+] Spirit Strike given element of user's choice

C Rank
~ [/] Rend moved to C rank and effect rebalanced

+ [+] Roost moved to C rank

+ [+] Riptide effect buffed
! (!) Surging Strikes added

! (!) Pounce added

+ [+] Dragonbreath granted range +1
+ [+] Dragon Tail effect buffed
! (!) Scale Shot added

B Rank
+ [+] Psyshield Bash given similar element clause of some OV arts

A Rank
! (!) Crush Claw added

! (!) Esper Wing added

+ [+] Booyah Bomb effect buffed
+ [+] Shell Trap effect buffed

+ [+] Fell Stinger effect buffed
+ [+] Horn Toss effect buffed

+ [+] Apocalyptic Crash effect buffed

S Rank
! (!) Booming Cry added

~ [$] Bleakwind renamed to Falcon Dive
! (!) Wind God added

! (!) Origin Pulse added

! (!) Swarm added

! (!) Foudryant added

+ [+] Geomancy effect buffed

OV Arts
! [R] Blood Moon moved to Stones OV
! (!) Guillotine added
+ [+] Hoarfrost given multiple elements and better AOE damage
! (!) Trump Card added
```

## (NEW) Stones
```diff
Auto
Stone Artifice
! [R] Moved to Automatic at B rank
+ [+] Stoneweaver rank requirements merged into Stone Artifice
+ [+] Base cost: 2000g → 1500g
+ [+] Upgrade upcharge removed
+ [+] HP cost removed

C Rank
! (!) Cupid Shot, Gear Grind, Shadow Sneak, Spirit Pulse, and Torrential Roar added

A Rank
! (!) Alluring Voice, Dust, Heaven's Fall, Iron Bash, and Night Daze added

S Rank
! (!) Atrocity, Brave Lion, Mistdancer, Savage Ire, and Titanic Might added

OV Arts
+ [+] Blood Moon effect reworked to work with Stones and buffed
! (!) Dark Void added
+ [+] Eviscerate effect buffed
! (!) Fleur Cannon added
```

## Magic
```diff
C Rank
! (!) Spectral Fist added for Anima
+ [+] Vengeant Blast moved to C Dark

B Rank
+ [+] Chaotic Flare effect buffed
+ [+] Blinding Light moved to B Light
+ [+] Shield of Faith effect buffed
! (!) All In added for Dark

A Rank
! (!) Above and Beyond added for Light
```

## Hybrid
```diff
General
+ [+] Can be used with weapons and spells, with the extra cost coming from the unused
- [-] Weapon-Specific extra uses generally increased

Weapon-Agnostic
! [R] Blazing Dragon → Vermilion Echo effect reworked
- [-] Lightning Rod extra uses: 3 → 4
~ [/] Frozen Star effect adjusted
+ [+] Crackerwhack effect buffed
+ [+] Sunset Burst effect buffed
~ [~] Umbral Depths stats adjusted

Weapon-Specific
+ [+] Vortex Thrust effect buffed
! (!) Izanagi and Hallowed Point added

+ [+] Crucible Crash effect buffed
+ [+] Hell Wheel effect buffed
! (!) Final Showdown added

! (!) Negative Pulse added

! [R] Storm Walker effect reworked
! (!) Serpentine Storm and Biellmann Blizzard added

+ [+] Raging Demon effect buffed
! (!) Voltaic Fists added

+ [+] Ancient Sun effect buffed
! (!) Soul Heart added

! (!) Yuki Onna and Fear Puppet added

! (!) Heavenly Furnace and Holy Banner added
```

## Movement
```diff
+ [+] Teleportation requirement: Dark S → Tactics S
```

## Armor & Mount
```diff
~ [$] Split from Misc into its own category
+ [+] Heavy Press / Momentum / Shadow Wings changed to use the range of their base weapon
+ [+] Heavy Press / Momentum take less uses
- [-] Shadow Wings takes more uses
+ [+] Triangle Attack requirements made less strict
```

## Tactical
```diff
~ [$] Split from Misc into its own category
```


# GEMS
## Attribute
```diff
+ [+] Higher tiers of Str/Mag/Spd/Def/Res/Con increased
+ [+] Presicion Up II through IV buffed
```

## Attack Modifier
```diff
~ [/] Thunder Attack/Damage Up made with Black Sand Steel
! (!) Ether Attack/Damage Up added
# These are for Neutral Anima!

! [R] Hunter gems expanded in ranks and rebalanced
+ [+] Double Attack IV & V activation rate buffed
! [R] Arts/Critical Heal gems now recover HP proportional to damage dealt
+ [+] Quickened Pulse IV through VI activation rate buffed
```

## (NEW!) Status Attack
```diff
! (!) Created; several gems moved from Attack Modifier to here
```

## Support
```diff
! [R] Affinity gems reworked; now grant extra support points 
! (!) Affinity Bubble added
```

## Defense
```diff
~ [/] Thunder Resist made with Black Sand Steel
! (!) Ether Resist added
! [R] Guard gems expanded in ranks and rebalanced
+ [+] Unbeatable IV & V activation rate buffed
+ [+] Pulse Smoke IV & V activation rate buffed
```

## (NEW!) Status Resist
```diff
! (!) Created; several gems moved from Defense to here
```


# SUMMONS
## General
```diff
! [R] Con growth given to most summons
# since it's something that can grow, most summons should grow it
+ [+] Summon uses increased
```

## Anima
```diff
! [R] Flare/Bolt/Wind/Ice/Earth consolidated into Elemental
# essentially, Elementals are the old Wisps, but a bit weaker and can't fly.

Wisp
~ [/] D rank spells → 2 B rank of choice
~ [/] [Element Focus] → B rank anima ability of choice
! (!) Allies can move through the wisp and absorb them to gain the spells and ability

Drake
+ [+] Great Fang → Master Fang
+ [+] B rank spells → A rank spells
+ [+] Neutral added
```

## Light
```diff
Valkyrie
+ [+] Croseus added
~ [/] Destrier → Unicorn Overlord
~ [/] Saint's Guard → Proof of Piety
+ [+] Cavalry Effect Null → Grani's Shield
```

## Dark
```diff
+ [+] Skull gained Heartseeker
+ [+] Devil gains option of other B rank Demonite Recoil weapons
+ [+] Revenant Crush Claw → Great Crush Claw
- [-] Mogall Drain Essence → Viral Vector
+ [+] Gargoyle Silver weapons → Gilded weapons

Necrodragon 
+ [+] Lck Base buffed to 5
+ [+] HP Growth buffed to 300%
+ [+] Lck Growth buffed to 20%
+ [+] Master Fang → Prime Fang
+ [+] Heartseeker → Sickening Aura + Venin Blood
+ [+] Poison immunity removed
# yes, that is a buff. to lower the facetiousness, now it can buff its defenses when it poisons itself
```

## Flying
```diff
~ [/] Griffon Defiant Mov → Iote's Shield
~ [/] Malig Mystic Down → Meteor Dive
# Meteor Dive fits better into Malig's more glass cannon nature in SP
```


# TERRAIN
## General
```diff
! (!) Mov Needed noted on the table
```

Natural
```diff
! (!) Sacred Land and Gold Vein terrain added
```

Non-Natural
```diff
! (!) Vulcan terrain added
```

Hazard
```diff
! (!) Stone Shards and Smoke terrain added
```

Magic
```diff
! (!) Malice Nest and Haze terrain added
```


# STATUSES
Positive
```diff
+ [+] Aggro damage reduction buffed
+ [+] Counter Heal+ healing increased
```

Negative
```diff
~ [/] Burn/+ Str reduction changed to physical damage reduction
~ [/] Daze+ Crit multiplier reduced, but guarantees critical hits
~ [/] Frostbite/+ Atk reduction changed to magical damage reduction
~ [/] Painful Cuts/+ Def/Res reduction changed to taking more damage
~ [/] Poison+ deals more damage
~ [/] Shock/+ now makes it harder for unit to make follow-up attacks
~ [$] Skill Seal renamed to Ability Seal
```


# CONSUMABLES
## Tonics
```diff
+ [+] (EX) Rainbow Tonic buffed
```

## Special
```diff
~ [/] Limit Breaker → Metis's Tome wording adjusted
```


IN DEVELOPMENT
- more S rank abilities for life skills, as stated before- tactics and spellcraft remain. i have vague concepts of what they could do, but they're still incomplete ideas.
- other things that you may or may not know...
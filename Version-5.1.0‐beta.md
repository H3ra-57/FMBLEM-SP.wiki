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


# SKILLS
## Weapons
- Arms added
> These burly, blunt-force bashers specialize in big, heavy, reckless offense, with more of a focus on self-damage than axes, and an added focus on self-status.

## Magic
- Core, Astra, and Chaos Magic added
> These three magic types have very powerful effects, but are a bit inflexible in their roles. Core Magic focuses the most on raw combat and selfish effects (the self), Astra Magic on support (the other), and Chaos Magic on debuffs and field manipulation (the wider world).

## Spellcraft
```diff
- [-] Phantom Essence perk removed
- [-] Well Studied Craft perk moved to B rank
- [-] Spell Manual creation reworked
# it was always a little weird to me, especially when tomes had the same uses as the original spells- having spell manuals be made directly and having them be a bit more expensive essence-wise just makes more sense.
! [R] Transmutation table adjusted to account for Core, Astra, and Chaos
```


# GEM CRAFTING
- Crafting result ranges adjusted
> It's currently out of scope, but I'm looking to integrate Gem Crafting further into the game's systems.


# FOR GMS
## Enemy Creation
- Custom Enemy page added
- CustomEnemyData page added
> I've been trying to address the criticisms levied at the Autolevel Enemy page's existence for a while- I think there should be a dedicated space for GMs to create enemies on the sheet with some tools to make it easier, I like having my enemies be consistent from map to map, and I think giving GMs a base for what an enemy of a class "should" look like stat-wise has some merit. However, for those later points, it does stifle things creativity-wise, and that stat consistency isn't something that NEEDS to be valued by everyone else. 
> I've tried adding MANY tools to the Autolevel Enemy page to make things more adjustable on an enemy-to-enemy basis, though I think a separate tool for those who do not want to interact with it at all, or for those that want to get way more experimental, will be good in general. Eventually, I want to soft-retire the autolevel enemy system in favor of adding stat and design notes for each class line, but that's out of scope for now.


# ABILITIES
## Sword
```diff
+ [+] Steady Stance Prt/Rsl and Avo/Dodge: +5, +15 → +6, +20
```

## Lance
```diff
+ [+] Steady Assault Atk and Hit/Crit: +5, +15 → +7, +20

- [-] Through the Heart no longer pierces damage reducing effects
# it still pierces damage negating effects and redirection
```

## Bow
```diff
- [-] Koshiya and Easy Pickings removed

! [R] Sniper's Nest reworked

! [R] Entrenched reworked
! (!) Shatter Shot added at B rank

- [-] Dread Ambusher restricted to the first effect placed each phase
! [R] Overwatch reworked
- [-] Sixth Sense Hit/Avo: +50 → +40
! (!) Zephyr Sense added at A rank
```

## Knife
> oops!
```diff
- [-] Untouchable stats: Str/Mag/Dex/Spd +7, Crit/Avo +30 → Str/Mag/Dex/Spd +6, Crit/Avo +25

Desperate Daggers
- [-] Hit/Crit/Avo/Dodge bonus: +30 → +25
- [-] Counter Range bonus: infinite → +1
```

## Fan
```diff
~~~
Inner Peace
- [-] Conditions restricted to being unable to equip Armor, Accessories, or Gems
- [-] Stat bonuses: Spd/Lck/Cha +5, Atk +5, Hit/Avo +30 → Spd/Lck/Cha +4, Hit/Avo +25
~~~
- [-] Jaws of Death miracle effect limited to once per turn
- [-] Flowing Form+ Avo/Dodge bonus: +35 → +30
- [-] Mechanical Rhythm Atk/Prt/Rsl/AS bonus: +7 → +5
```

## Whip
> whip abilities have been in a weird/rough spot for a while, so i gave them the knife treatment. not quite as dramatic, but still quite substantial
```diff
- [-] Dull Senses, Bane, Double Down, and Hellhound removed

+ [+] High Flier moved to C rank
+ [+] In Cold Blood given new effect: procs 50% tick of opponent's statuses that deal damage to them
+ [+] Splash Lash effect folded into Loud Crack
! (!) Temptation added at C rank

! (!) Dismantling and Pressure Point added at B rank
! [R] Rattler given Rattler+ stats and moved to B rank
# it did not need to take up 2 ability slots.

! (!) Manifest Authority and Pain Strike+ added at A rank
+ [+] Tangled Web allows unit to take the debuff they deal as a buff for themselves
~ [/] Tough Love moved to A rank and buffed to compensate
# now it does negligible damage to allies

! (!) Breaking Point added
+ [+] Chaos Chain buffed
```

## Baton
```diff
- [-] Blue Skies Atk bonus: +33% → +25%
+ [+] Rousing Form now includes Con
- [-] Standardbearer now includes Con
# this makes it less consistent, so it's technically a nerf?
```

## Anima
> Anima is kind of ridiculous. A lot of things need to get toned down some amount, but a lot of those things are very fun, so it's hard to find a balance.
```diff
- [-] Incinerating no longer ignores redirection
# so Fire Sync units would take damage from Incinerating attacks, but get the Mag bonus
! [R] Colorful Soul adjusted to account for Core, Astra, and Chaos

- [-] Snow Cloak must now spend uses to reduce foe's Crit mult, but can reduce multiplier multiple times

- [-] Mana Circuit given blow clause, but now grants Atk
! [R] Chain Lightning reworked
# this is one I'm worried to implement. people who have used Chain Lightning LOVE Chain Lightning- hell, I love Chain Lighning- so I don't want to just take it out back. 
! [R] Headwind effect reworked
! [R] Frozen Core effect reworked
~ [/] Land's Wrath end of turn hit removed, but end of combat hit now deals damage to Flying units 

+ [+] Rainbow Blessing Mag/Dex/Lck and Hit/Avo: +7, +20 → +8, +25
# this is effectively an s rank ability, so its stats should get closer to that
- [-] Meteor Light range restriction: no 1~2 → no inner 50%
~ [/] Biased Cognition stats: Mag/Dex/Lck +15, Hit/Crit/Avo/Dodge +30, Range +1 → Mag/Dex/Lck/Res +10, Hit/Crit/Avo/Dodge +25, Range +1
```

## Light
```diff
+ [+] The Allegiance now grants Hit +10
# this is the most impactful buff i will ever make to anything. lmao

+ [+] Avenger now grants AS +4

+ [+] Slayer now includes all light attacks
```

## Armor
```diff
+ [+] Bull Rush range requirement removed
```

## Cavalry
```diff
! [R] Soothing Breeze recovery: 25% if using 75% of Mov → 10% for every 25% of Mov used
- [-] Mighty Clash Atk/Prt/Rsl bonus: +3 per space → +2 per space
```

## Transform
> these poor things have been neglected for a while.
```diff
+ [+] Evenhanded Atk/Prt/Rsl and Hit: +3, +15 → +4, +20
+ [+] Odd Shaped Atk/AS: +4 → +5
+ [+] Relentless Pursuit Spd: +4 → +5

+ [+] Even Better HP recovery: 20% → 25%
+ [+] Last Breath Atk: +4 → +7
+ [+] Undaunted Prt/Rsl and Hit/Avo: +3, +25 → +5, +30
+ [+] Glare now reduces foe's Atk by 33%
+ [+] Gale Wings now grants Spd/Lck +5, and does not require combat
+ [+] Water Veil HP recovery: 20% → 30%

- [-] Rondo of Blood stat bonus gain restricted to Natural Weapons
~~~
Ursa Major
+ [+] HP: +10 → +15
- [-] Effective damage bonus requires 4 attacks to be made on them
~~~
+ [+] Swift Slashes also grants Dodge +20
+ [+] Hypnotic Wave Hit/Avo and Mov debuff: -35, -1 → -40, -3
! [R] Amalgam Voice reworked
! (!) Statue Guard added
+ [+] Wooly Lck/Def/Res bonus: +4 → +6
! [R] Stakeout now boosts all stats for each stack, but has a stat cap and loses the bonuses when unit attacks; grants range bonus and effective damage when stacks are at maximum
+ [+] Hound Special Might reduction: 50% → 66%

~ [=] Feather Fall: Atk +5 → Str/Mag +5
+ [+] Freerunner given Acrobat effects while transformed
~~~
Prideful Clash
+ [+] Hit bonus: +30 → +50
+ [+] Now reduces damage taken if unit cannot attack
~~~
+ [+] Dive Bomb given blow clause
! (!) Swan Lake added

! (!) Poison Dart added
+ [+] Coast Stalker now activates stats while unit is in Aquatic terrain
~~~
Ocean Tide
+ [+] Range increased to 2 spaces
+ [+] Crit/Avo bonuses: +15 → +20
~~~
Clobbopus
+ [+] Atk: +4 → +5
+ [+] Stat boost condition made more lenient
~~~
Killer Instincts
+ [+] Str/Spd and Hit/Crit bonuses: +5, +20 → +7, +25
+ [+] Stat boost condition made more lenient
~~~

! (!) Herculean added
! [R] Colony Defense fully reworked
+ [+] Silk Trap omniboost: +2 → +3

+ [+] Night Tide/Blood Tide/White Pool/Nightshade/Stormy Sky range increased to 2 spaces
+ [+] Night Tide Def/Res: +5 → +7
+ [+] Blood Tide Str/Dex: +5 → +7
+ [+] White Pool Mag/Spd: +5 → +7
~ [/] Nightshade bonuses: Crit +20 → Hit/Dodge +25
+ [+] Stormy Sky now grants Spd/Lck +10
! (!) Bronze Cast added

+ [+] Voice of the Sister/Brother now grant stat bonuses while transformed

+ [+] Velocity Atk/AS and Hit/Crit/Avo/Dodge: +7, +15 → +10, +25
+ [+] Marine Apex now includes Con
+ [+] Vicious Scowl AS, Avo, Dodge penalties: -10, -40, -20 → -15, -50, -25
! (!) Paved in Gold added
~~~
Neurotoxin
+ [+] Mov penalty: -2 → -3
+ [+] Atk/Prt/Rsl/AS and Hit/Crit/Avo/Dodge bonuses: +3, +15 → +5, +20
~~~
+ [+] Voice of Serenity now grants stat bonuses
- [-] All Heron Voice abilities disable one another
```

## Stone
> to a certain extent, these have also been a bit neglected. there's some cleanup i need to do here.
```diff
- [-] Stonebound Rage Hit/Crit/Avo/Dodge: +30 → +25
- [-] Beacon of Hope recovery bonus removed
# significant reduction in hope found
! [R] Gem of Delusion reworked
! [R] Prism adjusted to account for Core, Astra, and Chaos
! (!) Spatial Rend, Healing Heart, Torrential Roar, Pull the Strings, and Beguiling Charm added

+ [+] Vicious Scowl AS, Avo, Dodge penalties: -10, -40, -20 → -15, -50, -25
```

## Perform
```diff
! (!) Bladesong, Song of Victory, Everyman, Magical Secrets, Conductor, and Words of Creation added
```

## First Aid
```diff
+ [+] Graceful Fall buffed
+ [+] Healtouch moved to D rank
! (!) Good Measure added
+ [+] Surgical Blow moved to B rank
! [R] Elixir of Eternity reworked into Anesthesia
! (!) Conservation of Life added
```

## Brewing
```diff
+ [+] Dilution Prt/Rsl bonus: +3 → +4
! (!) Freebie and Alchemize added
+ [+] Berserker Brew Str/Mag/Dex/Spd bonuses: +5 → +7
+ [+] Sweet Indulgence debuffs: Atk -7 → Atk -10, Hit/Crit -30
```

## Mercantile
> Yeah I see why Tycoon is that expensive now.
```diff
! (!) Socialite and Big Pharma added
~~~ 
Money Game
~ [/] Gem chance reduced, but now obtained after any combat
- [-] Cost for activation: any gem → 10,000g
~~~ 
```

## Smithing
```diff
- [-] Auto-Weapon nerfed
- [-] Ultraboost stat bonuses nerfed
# oops!
```

## Spellcraft
```diff
! [R] Chromatic Aberration adjusted to account for Core, Astra, and Chaos
! (!) Core of All, Glittering Stars, and Unreality added
```

## Prowess
```diff
! (!) Odd Weaponry added, encompassing Core, Astra, and Chaos
! [R] Arms added to Heavy Prowess
! [R] Batons and Stones moved from Heavy/Medium to Odd
```

# CLASSES
## Universal/Hybrid
```diff
+ [+] Magic/Weapon hybrids, Magic/Magic hybrids, and All Spell uses x2 learn requirements made more lenient to account for Core, Astra, and Chaos
```

## Sword
```diff
~ (*) Fixed description for Spellsword line's HP scaling
```

## Lance
```diff
- [-] Skirmisher line effect scaling reduced
# While other abilities' scaling effects are being moved away from that 10% value, Atk is something that is much easier to scale (with, for example, high Mt weapons like Greatlances). As such, it seems fine for skirmisher to be hit with the 10%
```

## Axe
```diff
- [-] Wrath+ HP range made the same as Wrath
```

## Bow
```diff
Shrike line
~ [/] Shrike's Stride effect now only affects Atk, but boosts it more
# Prt/Rsl buff is kept in higher tiers
~ [/] Eagle's Prey Atk/Prt/Rsl scaling reduced, but Crit scaling added
```

## Brawling
```diff
+ [+] Roughneck lower tiers' % effect scaling increased
```

## Whip
```diff
+ [+] Fixer & Templar lines now have their debuffs on a condition
```

## Anima
```diff
+ [+] Dryad lower tiers block statuses from terrain they create
```

## Light
```diff
+ [+] Diviner line buffed
# rather than debuffing foes, it gives itself bonuses
```

## Dark
```diff
- [-] Witch line made weak to Monsterslaying weapons
```

## Armor
```diff
~ [/] Mage Armor line stats adjusted
```

## Stone
```diff
! [R] Adaptive Shift line reworked
# it didn't really... DO anything before, though that's a consequence of my tinkering with things.
```

## First Aid
```diff
~ [/] Nurse line item healing bonus and stat bonus effect adjusted
```

## Brewing
```diff
Brewer line
+ [+] HP scaling increased
+ [+] Now creates more tonics and consumable items
- [-] Restorative AOE moved later
```

## Spellcraft
```diff
~ [/] Student line tier 2 and above Tome rank requirements adjusted in wording 
+ [+] Esper line Hit effect scaling increased
```


# LINEAGES
> Rounding out our lineage count to 40 laguzforms and 20 stonekin! otherwise, some preemptive balance considerations
## Beast Laguz
```diff
! (!) Raccoonform added
```

## Bird Laguz
```diff
+ [+] Heron Laguz granted new natural weapon, alongside Galdrs
! (!) Swanform added
```

## Aquatic Laguz
```diff
! (!) Frogform added
```

## Insect Laguz
```diff
! (!) Antform added
~ [/] Beeform Str/Dex/Spd equalized
```

## Dragon Laguz
```diff
! (!) Brass Dragonform added
```

## Dragonkin
```diff
- [-] Dragon of Hope healing reduced
~~~
Dragon of Power
- [-] Extra damage reduced at higher tiers
+ [+] Deals effective damage earlier
+ [+] Grand Dragon of Resolve effective damage: +10 → +15
~~~
! (!) Dragon of Space added

- [-] Dragon of Wisdom minimum durability increased at higher tiers
```

## Beastkin
```diff
- [-] Grand Strider Beast bonus follow-ups: every 2 Mov → every 3 Mov

! (!) Nurturing Beast added
~~~
Trickster Beast
! [R] Equipment swap effect limited to Stones before Grand Esoteric Beast, but pushed earlier and includes Accessories
~ [/] Grand Esoteric Beast can only use one Stone, but reduces use cost to 1
~~~
Warpath Beast
- [-] Str/Mag/Def/Res scaling reduced in later tiers
- [-] Grand Linebreaker Beast range: 3 spaces → 2 spaces
~~~
```

## Faekin
```diff
! (!) Wave Kin added
```

## Constructkin
```diff
! (!) Wood-Forged added
```

## Monsterkin
```diff
! (!) Alluring One added
```


# WEAPONS
## General
```diff
+ [+] Laguz-slaying rare weapons buffed stats across the board
! (!) Stonekin-slaying rare weapons added
```

## Lances
```diff
! (!) Wicked Pike added
~ [=] Weapons that needed Crescent Sickle for smithing swapped for Wicked Pike
+ [+] Brightstorm Spear given Wicked Pike as additional smithing prerequisite
- [-] Crescent Sickle moved to Special Lances and A rank, made uncraftable, and + version removed
# I just don't like it very much.
```

## Knives
```diff
+ [+] Piercing Dirk stats and effect buffed
```

## Fans
```diff
+ [+] Orochi's Fangs stats buffed
! [R] Sudarshana now activates against whip users
```

## Whips
```diff
- [-] Shul Shagana stats nerfed
! [R] Gringham now activates against arm users
```

## Thunder Spells
```diff
~ (*) Plasma renamed to Static
```

## Hybrid Spells
```diff
! (!) Core/Astra/Chaos + Anima/Light/Dark hybrid spells added
```

## Magicite
```diff
! (!) Core/Astra/Chaos magicite lines added
```

## Laguz Weapons
```diff
! (!) Tail, Heron Wing, Tongue, and Bronze Breath added
```

## Stones
```diff
! [R] Darkstone stats and effect reworked
! (!) Lightstone, Wildstone, Greatstone, Corestone, Astrastone, Chaosstone, Adamantstone, Masterstone, and Originstone added
~ [=] Divinestone and Fellstone stat bonuses increased, but rank increased as well
- [-] Divinestone+ & Fellstone+ Weight increased
```

## Unarmed Weapons
```diff
! (!) Channel Spirit/Star/Chaos and Invoke Order/Galaxy/Madness added
```

## Misc
```diff
! (!) Mantra/Starry/Warped Card added
```


# ARMOR
## Tradeoff
```diff
! (!) Assault Vest and Pacifist Plate added
+ [+] Tight Corset moved to Armor and given Prt/Rsl +2
```

## Channel Element
```diff
! (!) Channel Spirit/Star/Chaos and Invoke Order/Galaxy/Madness added
```


# ACCESSORY
## Staves
```diff
! (!) Core/Astra/Chaos Staff and Chakra/Sunbeam/Havoc Scepter added
```

## Magicite
```diff
! (!) Core/Astra/Chaos magicite lines added
```

## Extensions
```diff
! [R] Shadow Coat reworked
! (!) Macho Brace added
```

## Books
```diff
! (!) Central Cosmology, Starry Almanac, Shifting Scripts, Deva's Grimoire, Temporist's Grimoire, and Kaiju's Grimoire added
```

## Stones
> i feel like stones used as accessories should be a bit weaker than using them as weapons.
```diff
- [-] Bonus stats decreased when used as an accessory
! [R] Darkstone stats and effect reworked
! (!) Lightstone, Wildstone, Greatstone, Corestone, Astrastone, Chaosstone, Adamantstone, Masterstone, and Originstone added
~ [=] Divinestone & Fellstone stat bonuses increased, but rank increased as well
- [-] Divinestone+ & Fellstone+ Weight increased
```


# COMBAT ARTS
> Put in some work to equalize the ranks you can find combat arts of different elements. It's still a bit unbalanced, but it's more balanced now.
> Also, the new magic types being hidden until now is the reason why some combat arts were unelemented and there were some missing hybrid arts. I wasn't ACTUALLY gonna leave swords with just one hybrid art ;P
## Swords
```diff
~ [/] Starfall Rondo given Astra element
+ [+] Sword of Valor effect buffed
```

## Lances
```diff
~ [/] Brightsplitter given Astra element
~ [/] Exseal given Core element
```

## Axes
```diff
~ [/] Soul Buster given Core element
~ [/] Energy Destruction given Chaos element
```

## Bows
```diff
- [-] Smart Beam removed
~ [/] Metal Blast moved to C rank and effect rebalanced
! (!) Arc Conduit added
! [R] Silent Squall effect reworked
~ [~] Spirit Slayer moved to A rank and buffed to compensate
~ [/] Sacred Cannon given Core element
! [R] Frontier Legend effect reworked
```

## Knives
```diff
~ [/] Gemini Loop given Astra element
~ [/] Shadow Art given Chaos element
```

## Brawling
```diff
~ [/] Megaton Slam moved to A rank and rebalanced
~ [/] Mighty Blow given Chaos element
~ [/] Scattered Frost moved to S rank and buffed to compensate
```

## Fans
```diff
~ [/] Mirage Ray given Astra element
```

## Whips
```diff
~ [/] Heat Haze moved to C rank and rebalanced
~ [/] Gamma Blast given Astra element
~ [/] Hypno Whip given Chaos element, moved to A rank, and rebalanced
~ [/] Storm Spin moved to A rank and buffed to compensate
~ [/] Starstrike moved to S rank and buffed to compensate
```

## Batons
```diff
~ [/] Smoke and Mirrors given Core and Chaos elements
```

## Stones
```diff
+ [+] Eviscerate now grants Con
```

## Magic
```diff
! (!) Arts learned with Core/Astra/Chaos added
```

## Hybrid
```diff
Weapon-Agnostic
! (!) Evil-Sealing Circle, Meteor Shower, and Three Furies added

Weapon-Specific
! (!) Dimension Ripper and Entropic Gash added to Swords

! (!) Luminous Abyss added to Bows

! (!) Six-Armed Vajra added to Brawling

! (!) Demontide added to Fans

! (!) Heavy Mob Cemetery, Six Feet Thunder, and Gold Rush added for Arms

~ [/] Alcyoneus changed to Astra element
```


# GEMS
> Gems have proven to be pretty useful! Though, I think some have been a bit more useful than others
## General
```diff
- [-] Later tiers of gems generally made more expensive resource-wise
```

## Attribute
```diff
~ [/] Constitution Up and Precision Up now made with Con Tonics
```

## Attack Modifier
```diff
! (!) Core/Astra/Chaos Attack/Damage Up added
+ [+] First Attack Plus III made craftable at base, First Attack Plus V made craftable with an upgrade
+ [+] Arts Heal I made craftable at base, Arts Heal III made craftable with an upgrade
+ [+] Critical Heal I made craftable at base, Critical Heal III made craftable with an upgrade
~~~
Quickened Pulse
# yeah i was talking about this one. lol
- [-] Gold cost increased
- [-] Activation Rate scaling reduced
- [-] Quickened Pulse III made craftable with an upgrade, Quickened Pulse V made uncraftable
~~~
```

## Status
```diff
Doom Attack/Plus
- [-] Doom limited to 2 turns and 50% of damage dealt
~ [/] Costs brought in line with other Status gems
~ [/] Now made with Con tonics
```

## Support
```diff
+ [+] Red Thread now made with Con tonics
```

## Defense
```diff
! (!) Core/Astra/Chaos Resist added
~ [/] Unbeatable now made with Con tonics
```

## Status Resist
```diff
+ [+] Divine Protection costs reduced and now made with Con tonics
~ [/] Good Footing now made with Con tonics
```


# SUMMONS
## Dark
```diff
Summon Devil
~ [=] Crescent Sickle → Wicked Pike
+ [+] Leo Cannon added to choosable weapons
```


# TERRAIN
## Magic
```diff
! (!) Fairy Lights terrain added
```


# CONSUMABLES
## Class Change
```diff
! (!) Cannonball added
```

## Traps
```diff
+ [+] Noxious Mine damage: 10% → 20%
```

## Money
```diff
~ [$] Gems renamed to Jewels
```
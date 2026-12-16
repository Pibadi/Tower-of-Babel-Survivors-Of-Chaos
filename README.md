<p align="center"><img src="images/banner.png" alt="Babel Forge" width="100%"></p>

<p align="center"><b>English</b> · <a href="README.ru.md">Русский</a></p>

# Babel Forge

Babel Forge is a big content mod for **Tower of Babel: Survivors of Chaos**. In the base game a legendary item is where the road ends. With the mod it is where the road starts: legendaries come in fifteen tiers, and each tier glows on the floor in its own colour. On top of that there are 405 items in 45 sets, runes and runewords, gems, 131 new cards to pick during a run, two hundred stars for every hero, twelve trials with laws of their own and a caravan to trade with.

It still plays like the tower you know: same heroes, same floors, same crowds, just a lot more to chase. The mod keeps its own save and does not change your regular one.

> **The mod speaks English and Russian** and follows the language of the game. Some screenshots below were taken in Russian.

<p align="center"><a href="../../releases/latest"><b>Download version 0.7</b></a> · <a href="#installation">How to install</a> · <a href="ROADMAP.md">Roadmap</a></p>

| | Base game | With Babel Forge |
|---|---|---|
| Tiers of a legendary item | one | 15, each with its own light |
| Set items | none | 405 items in 45 sets |
| Legendary properties | the game's own | 74 more |
| Runes | 24 | 60 more, and 68 runewords |
| Gems | 7 kinds | 50 more, with 5 qualities and 2 to 4 properties |
| Hero tree | the Soul Hearth | plus 40 new attacks in the Hearth itself, a constellation and 200 stars of the Firmament |
| Level-up choice | skills | plus 131 tower cards, and one of them gives you five to choose from |
| Events during a run | none | 16, and guardians that protect rare finds |
| Blessing Altar | 8 tabs | 4 more tabs, 16 blessings |
| Run rules | floor difficulty | 25 modifiers to choose from |
| Runs with a special law | none | 12 trials with 4 circles each, 12 relics, a daily trial |
| Gold of a run | little to spend it on | 18 goods at the merchant, a bazaar, six mercenaries |
| High-level skills | bigger numbers | 24 evolutions with new behaviour |

## Contents

- [New in 0.7](#new-in-07): the caravan, a bazaar between runs, orders, six mercenaries, five cards to choose from
- [New in 0.6](#new-in-06): twelve trials, relics, a daily trial, windows in the style of the game
- [New in 0.5](#new-in-05): gems with several properties, cards like the game's own, a plate on the title screen
- [New in 0.4](#new-in-04): tier guardians, new attacks for every hero, the minimap, new blessings
- [New in 0.3](#new-in-03): English, the Depths of the Hearth, the Firmament as a tree, runes and gems at the blacksmith
- [New in 0.2: Legacy of Babylon](#new-in-02-legacy-of-babylon): tiers with their own light, sets, runes, gems, the Firmament, cards, nine new events
- [Everything else the mod adds](#everything-else-the-mod-adds): the forge, new legendaries, houses, modifiers, evolutions, feats, comfort
- [Keys](#keys) · [Installation](#installation) · [Removal](#removal) · [Good to know](#good-to-know) · [License](#license)

## New in 0.7

Version 0.7 is about the **Caravan**. Runs bring plenty of gold, and there was next to nothing to spend it on. Now the wandering merchant remembers what you buy, keeps a bazaar between runs, hands out orders and has people for hire.

<img src="images/h-caravan.png" alt="The Caravan" width="100%">

You will find it all on the new Caravan tab of the mod window (F8).

<img src="images/caravan-tab.png" alt="Caravan trust and the bazaar" width="100%">

- **The bazaar.** Six lots, fresh after every run: runes, gems, a legendary of a known house up to tier X, a card or Sparks. Like something but short on gold? Hold one lot and it waits for you at the same price.
- **Delivery.** A courier brings the item or the card at the start of your next run.
- **Orders.** Three out of sixteen are always on the board: break two guardian seals, win without buying anything, fend off a raid. Each pays trust and a rune or a gem. Don't like one? Replace it for gold.
- **Prices.** They follow your average income over the last ten runs, so they make sense on floor 3 and in Chaos alike.

Trust grows with purchases, orders and raids you fend off. Every rank adds 3% to your discount and unlocks new goods.

| Rank | Trust | What it unlocks |
|---|---|---|
| I | 100 | Ban Seal, Blessing Chalice, Drover's Boots |
| II | 300 | Caravan Whetstone and Travelling Cloak |
| III | 700 | A fourth place at the counter, Finder's Lantern and Elite Call |
| IV | 1400 | The Hourglass and Treasure Map |
| V | 2500 | Phoenix Feather |

<img src="images/h-shop.png" alt="The merchant's counter" width="100%">

The merchant now has eighteen goods instead of six, and the shop no longer closes after the first purchase, so take as many as you can afford. Nothing catches your eye? Ask for other goods, but the price of asking doubles every time.

<img src="images/caravan-shop-ru.png" alt="The wandering merchant's shop" width="100%">

| Goods | What you get |
|---|---|
| **Reroll Scroll** | Three skill rerolls |
| **Magnet Orb** | For ten seconds all experience and gold fly to you |
| **Caravan Whetstone** | 15% more damage until the end of the run |
| **Travelling Cloak** | 12% less damage taken until the end of the run |
| **Finder's Lantern** | Item tier luck is 1.5 times higher |
| **Elite Call** | Elites appear 1.5 times more often |
| **The Hourglass** | 25% more experience |
| **Treasure Map** | A guarded chest appears nearby |
| **Phoenix Feather** | One extra revival |

A price is a share of the gold you have collected during the run, so expensive things stay expensive on any floor.

<img src="images/caravan-icons.png" alt="Goods and people of the caravan" width="100%">

<img src="images/h-men.png" alt="Six mercenaries" width="100%">

Before a run you can hire one companion. They stay for a single run and do a single job.

| Mercenary | What they do |
|---|---|
| **Erra**, loot gatherer | Pickup radius is 60% larger, and every 45 seconds all experience and gold are pulled to you |
| **Ninsun**, healer | While health is below 60%, restores 1.5% per second |
| **Adad**, elite archer | Every two seconds shoots a nearby boss, guardian or elite |
| **Lugal**, shield bearer | Every 10 seconds takes a hit on the shield: you receive a third of the damage |
| **Nabu**, event cartographer | Events come a quarter more often, the first one after just a minute |
| **Tamkar**, bookkeeper | 25% more gold, and merchant goods are 10% cheaper |

<img src="images/caravan-men-ru.png" alt="Mercenaries on the Caravan tab" width="100%">

Mercenaries do not go on trials: the conditions there are the same for everyone.

<img src="images/h-raid.png" alt="Caravan raid" width="100%">

A new event, the sixteenth. For a minute and a half raiders march on the wagon in waves. If it survives, the caravan gives you one item for free.

<img src="images/caravan-raid.png" alt="Guarding the wagon" width="100%">

<img src="images/caravan-rescued.png" alt="Free goods from the rescued caravan" width="100%">

<img src="images/h-five.png" alt="Five Roads" width="100%">

A new legendary tower card. Take Five Roads, and until the end of the run every level-up offers five cards instead of three. The two outer ones always come from the tower.

<img src="images/five-roads-ru.png" alt="Five cards on level-up" width="100%">

<img src="images/h-aim.png" alt="The special attack picks its target" width="100%">

With "Automatic special attack" on, the hero now decides whom to hit: the boss first, then a guardian, a marked beast or the bounty hunter, then elites, and only after that the nearest enemies. If the strike would reach nobody, the hero waits and saves mana. The button works as before.

### Also in 0.7

- The merchant, the altar and the obelisk open in the same frame as the level-up window.
- Notifications are smaller and more transparent, and they no longer sit on top of the fight: they run down the right side.
- The merchant is sure to come at least once if a run lasts longer than four minutes.
- Properties and cards that ask for gold now look at the usual income of the floor. On high floors the old threshold used to fill up within a minute.

## New in 0.6

Version 0.6 is about **Trials**: twelve runs, and in each of them the tower lives by a law of its own. A flame you have to feed with kills. A usurer who comes every minute. A tower that gives you no skills.

<img src="images/h-trials.png" alt="Twelve trials" width="100%">

You pick a trial right in the elevator or Chaos Dungeon window. It shows the law, the modifier, three cards you will hold from the first second and the relic you get for winning.

<img src="images/trial-lift.png" alt="Choosing a trial in the elevator window" width="100%">

| Trial | Its law |
|---|---|
| **The Fading Lamp** | The flame fades and kills feed it. The weaker the light, the closer the dark, and once it is out your life drains too |
| **The Hourglass** | It turns once a minute: kill almost as many as the minute before, or the enemies get stronger |
| **The Usurer's Debt** | A third of your gold is taken every minute. Paying makes you stronger; if you cannot pay, a collector comes |
| **The Scribe's Circle** | 60% more damage inside the circle, 60% less outside. It keeps moving and shrinking |
| **Gates of the Six** | Tier guardians come one after another, up to six in a run |
| **The Mute Tower** | You get a single skill. Every level brings a tower card instead |
| **Seven Seals** | Random modifiers fall on the run one by one and stay until the end |
| **The Pendulum** | By day you hit harder and get hurt more, by night the other way round. It swings every 12 seconds |
| **Nine Lives** | No health bar. Any hit takes one of your nine lives |
| **Great Hunt** | While a marked beast roams the tower, everyone else takes half damage |
| **The Pillar of Salt** | Your power grows while you stand still, but the ground will not let you stand for long |
| **The Ascent** | You start weak and gain strength with every level |

<img src="images/trial-lamp.png" alt="The Fading Lamp in a fight" width="100%">

Every trial has four circles. Winning one opens the next.

| Circle | Where | Enemy health | Enemy damage | Run reward | Sparks for the first win |
|---|---|---|---|---|---|
| I | floor 3 and up | ×1 | ×1 | +30% | 40 |
| II | floor 9 and up | ×1.25 | ×1.15 | +45% | 80 |
| III | floor 16 and up | ×1.6 | ×1.3 | +60% | 150 |
| IV | Chaos 15 and deeper | ×2 | ×1.5 | +80% | 300 |

Your own modifiers and difficulty sliders do not apply to trials: the rules are the same for everyone.

<img src="images/h-relics.png" alt="Twelve relics" width="100%">

Winning a trial gives you its relic. You can wear it in any run, and it grows with the circles you clear. Once eight relics reach level II, a second slot opens.

<img src="images/trial-icons.png" alt="Trial and relic icons" width="100%">

- **The Undying Lamp**: a light around you strikes everyone nearby once a second.
- **Frozen Sand**: when you drop below a third of your life, enemies around you freeze and you heal.
- **The Ninth Life**: every so often a hit does no damage at all.
- **Hunter's Mark**: the toughest enemy nearby takes far more damage.
- **Key to the Gates**: a tier guardian comes on the third minute.

<img src="images/trials-relics.png" alt="The Trials tab and relics" width="100%">

<img src="images/h-daily.png" alt="Daily trial and records" width="100%">

- **Daily trial.** A new mix of law, modifiers and cards every day, the same for every player. It works offline. The first win of the day pays Sparks, a rune and a gem.
- **Records.** The mod keeps your best score in every trial, and the Journal shows which runs were trials.
- **Mastery signs.** Every law has a goal of its own, such as beating the hourglass five times or keeping six lives out of nine.
- **Eleven new feats.**

<img src="images/h-native.png" alt="Windows made of the game itself" width="100%">

The F8 window now looks like the game's own windows: the same frame, tabs, arrows, bars and buttons.

<img src="images/window-native.png" alt="Mod settings" width="100%">

- Pop-up messages no longer cover the boss bar.
- Fixed a 0.5 bug: altars, circles, coins and other things on the floor were twice as large as they should be.

## New in 0.5

Version 0.5 is about gems and about looks. Gems now carry several properties, and the mod's cards and windows look like they were drawn together with the game.

<img src="images/h-rolls.png" alt="Gems with rolls" width="100%">

Every gem has two to four properties, and each property rolls a number of its own. The card shows how low and how high it can go, and a perfect roll gets a star.

| Rarity | Properties | For example | Chipped | Royal |
|---|---|---|---|---|
| Common | 2 | Ningal's Ruby Shard | +1.8% life, +2% life recovery | +7.2%, +8% |
| Uncommon | 2 | Bloodstone | +5.5% crit damage, +3.5% damage to bleeding enemies | +22%, +14% |
| Rare | 3 | Crown of the Elite | +18% damage to elites, +2.5% chance of magic items, +5.5% crit power to elites | +72%, +10%, +22% |
| Rarest | 4 | Titan's Blood | +10% to all damage, +0.9% life, +2.5% damage to nearby enemies, +2.5% crit damage | +40%, +3.6%, +10%, +10% |

These are middling numbers: on your gem each one can be a fifth lower or a quarter higher.

- Three gems of the same kind and quality merge into a better one, and it keeps the best roll of each property.
- Cutting a gem for Sparks raises its quality and leaves its lucky rolls alone.
- Gems from older versions are safe. Your stock gets its rolls on the first start, never lower than what you had.

<img src="images/gem-icons.png" alt="All 50 gems" width="100%">

<img src="images/h-cards-look.png" alt="Cards like the game's own" width="100%">

Runes, gems, runewords, Hearth nodes and Firmament stars now have cards in the style of the game: a stone frame, a colour for each rarity, one property per line.

<img src="images/gem-rune-cards.png" alt="Gem and rune cards in the bag" width="100%">

- **Rune cards** list the words that need the rune. Words you already have the runes for are marked with a star.
- **Node and star cards** show what each level gives, what it costs and which button does what.
- **The pictures** of all gems and runes are twice as large, with a bold dark outline, and the bag no longer squeezes them.
- The mod window and the pop-up messages got the same frame.

<img src="images/node-card.png" alt="A node card in the Soul Hearth" width="100%">

<img src="images/h-badge.png" alt="On the title screen" width="100%">

There is now a plate under the main menu with the name of the mod and the installed version. Click it to open this page, so checking for an update takes one click from the game.

<img src="images/title-badge.png" alt="The mod plate on the title screen" width="100%">

## New in 0.4

Version 0.4 is about the fight. The rarest loot now has someone standing in front of it, every hero gets attacks of their own, and the minimap shows you where to run.

<img src="images/h-guardians.png" alt="Tier guardians" width="100%">

An especially rare find may be sealed. You see the item at once, but you cannot pick it up until you beat its guardian, and you have 90 seconds for that.

<img src="images/guardian-icons.png" alt="Masks of the six guardians" width="100%">

| Guardian | How it fights |
|---|---|
| **Girra**, Guardian of the Forge | throws rings of fire and brings down heat underfoot |
| **Shahan**, Guardian of Ice | strikes with a fan of ice spears and leaves freezing circles |
| **Ramman**, Guardian of the Storm | releases wandering lightning and strikes the ground with bolts |
| **Kulitta**, Guardian of the Mire | spills rotten water and calls its own |
| **Namtar**, Guardian of Curses | sends wandering orbs and lunges at the hero |
| **Lamassu**, Guardian of the Gates | rams the hero, and the ground around ripples in a ring |

<img src="images/guardian.png" alt="Fighting Shahan, Guardian of Ice" width="100%">

- At two thirds and at one third of its health a guardian shields itself for two seconds.
- Beat it and you get the item, Sparks, runes and gems, and sometimes the item goes up a tier.
- If you run out of time the item is still yours, one tier lower.
- 8 new runewords, 8 new cards and an event that calls a guardian are made for this hunt.

<img src="images/h-techniques.png" alt="New hero techniques" width="100%">

The new branches of the Soul Hearth no longer give plain bonuses. Each one is now a **technique**: a separate attack the hero never had before. There are 40 of them, 8 for each hero.

<img src="images/technique-icons.png" alt="All 40 techniques" width="100%">

| Hero | Techniques |
|---|---|
| **Warrior** | Anvil, Blood Crescent, Circling Shields, Lion's Roar, Boulder from the Sky, Boomerang Axe, Field Campfire, Trophy Sword |
| **Wizard** | Circle of Fire, Ice Star, Storm Cloud, Whirlpool, Forbidden Sign, Comet, Mirror Shards, Searing Gaze |
| **Hunter** | Hunting Falcon, Fan of Arrows, Powder Keg, Trap, Wolf, Strike from the Shadows, Heavy Arrow, Healer's Brew |
| **Fighter** | Hail of Fists, Iron Wave, White Crane, Tiger, Dragon's Breath, Palm from the Sky, Circle of Void, Dice |
| **Skullcrusher** | Flying Skulls, Blood Mark, Black Spear, Plague Cloud, War Drum, Ancestral Totem, Spirit Bear, Whirl of Tomahawks |

The anvil hurls red-hot ingots for five seconds, the whirlpool drags the crowd together, the falcon finds its prey on its own. Small nodes teach the technique, notables add ways to set it off, keystones change it completely.

<img src="images/hearth.png" alt="The Steel Storm branch in the Soul Hearth" width="100%">

<img src="images/h-stars.png" alt="Two hundred new stars" width="100%">

The stars of the Firmament no longer do what the tower cards do. Their names and the ones you have lit stay, the effects are all new:

- **strength that grows during the run**: with every minute, level, elite, event or card;
- **changes to the run itself**: how often events come, how lucky your finds are, how strong your runewords get.

Every node and every star now has a picture of its own.

<img src="images/star-icons.png" alt="Pictures of the Firmament stars" width="100%">

<img src="images/h-blessings.png" alt="New blessings" width="100%">

The Blessing Altar has four more tabs. They cost the same gold, each blessing has 25 levels, and you can take back what you spent whenever you like.

| Tab | Blessings and what they give at level 25 |
|---|---|
| **Techniques** | Lion's Grip: techniques hit 25% harder. Long Trail: they last 30% longer. Double Swing: 10% for a technique to launch twice. Call of the Ancestors: 25% for a special attack to call a random technique, even one you have not learned |
| **Finds** | Winged Key: 7.5% for a legendary find to go up a tier. Stardust: 30% more Sparks. Full Pantry: 10% for a legendary item to drop as a pair. Cut Stone: facets are 15% stronger |
| **Hunt** | Hunter's Eye: 30% more damage to guardians. Stone Skin: they deal 25% less damage to you. Knock at the Gates: guardians come one and a half times as often. The Broken Seal: 20% for one more tier after a win |
| **Craft** | Scribe's Hand: 15% for a rune to be a rank higher. Clear Water: 15% for a gem to be of better quality. Magic Circle: 20% for a rune or a gem to drop as a pair. Honest Scales: cutting gems and inscribing words costs 25% less |

<img src="images/altar.png" alt="Blessings of the guardian hunt" width="100%">

<img src="images/h-map.png" alt="Minimap" width="100%">

A round map in the corner shows enemies, elites, bosses, events and good loot around the hero. F5 hides it and brings it back; the corner, size, range and opacity can be changed in the mod window.

The map also shows the **Golden Trail**: all ten piles of gold now lie there at once and glow, so there is no more guessing where to run.

<img src="images/trail.png" alt="The Golden Trail on the floor and on the minimap" width="100%">

<img src="images/h-bag.png" alt="Runes and gems in the bag" width="100%">

The mod's runes and gems are now in the game's own bag, right after the native ones. The tooltip tells you how many you have and which runewords need them.

<img src="images/bag.png" alt="Babylonian runes in the bag of the game" width="100%">

## New in 0.3

Version 0.3 built the mod into the tower itself: the new things grow right in the Soul Hearth and stand on the blacksmith's page, not only in the mod window.

<img src="images/h-depths.png" alt="Depths of the Hearth" width="100%">

The Soul Hearth has grown: every hero gets 8 new branches with 192 nodes, four to the left of the game's tree and four to the right.

| Node | Cost | How many you can take in a branch |
|---|---|---|
| Small | 1 point | all, up to three levels each |
| Notable | 3 points | all |
| Keystone | 5 points | one of two |

The points are separate from the game's: one for every floor, every win and every star of a feat. You can take them back for free at any time.

<img src="images/h-tree.png" alt="The Firmament as one tree" width="100%">

All two hundred stars are now on a single map in a window of its own. Drag it with the mouse, zoom with the wheel, light the stars next to the ones you already have. It opens from the mod window and from the Soul Hearth.

<img src="images/heaven.png" alt="The Firmament: twenty branches around the hero" width="100%">

<img src="images/h-smith.png" alt="At the blacksmith" width="100%">

The gem and rune pages of the blacksmith in the tower have a switch: the game's own on one side, Babylonian gems and runewords on the other. Right-click an item on the hero or in the bag, then click what you want to put in.

<img src="images/smith.png" alt="Babylonian gems on the blacksmith's page" width="100%">

<img src="images/h-english.png" alt="English" width="100%">

Items, runes, cards, stars, feats and settings are all in English. The mod takes the language from the game; to choose it by hand, use the last tab of the mod window.

**Fixed in 0.3**

- The mouse pointer no longer hides behind the mod window and the event windows.
- The Comfort tab opens without errors.
- "Save mana" now really keeps the share you set.
- Escape closes only the mod window, without opening the game menu under it.

## New in 0.2: Legacy of Babylon

Version 0.2 is about loot. You can now see what dropped before you run up to it, and most runs bring home something that fits a new build.

<img src="images/h-tiers.png" alt="Fifteen tiers" width="100%">

The tier is decided the moment an item drops. The circle on the floor and the pillar of light show its colour right away, and finds of tier VIII and up are also announced at the top of the screen. Every tier makes all properties of the item stronger, the legendary one included: at XV they are almost two and a half times what they were at I.

<img src="images/tiers.png" alt="Items of different tiers on the floor, each in a pillar of its own colour" width="100%">

| Tier | Name | Power | Tier | Name | Power |
|---|---|---|---|---|---|
| I | Legendary | ×1.00 | IX | Solar | ×1.67 |
| II | Tempered | ×1.06 | X | Heavenly | ×1.78 |
| III | Noble | ×1.13 | XI | Primeval | ×1.90 |
| IV | Royal | ×1.21 | XII | Chaotic | ×2.02 |
| V | Temple | ×1.29 | XIII | Divine | ×2.15 |
| VI | Runic | ×1.38 | XIV | Eternal | ×2.29 |
| VII | Stellar | ×1.47 | XV | Babylonian | ×2.43 |
| VIII | Lunar | ×1.57 | | | |

Any of them can drop, even XV. The higher the item level, the better the odds:

| Item level | V or higher | X or higher | XIII or higher | XV |
|---|---|---|---|---|
| 10 | 5% | 0.12% | 1 in 11,000 | 1 in 60,000 |
| 30 | 11% | 0.7% | 1 in 750 | 1 in 2,300 |
| 51 | 22% | 3.3% | 1 in 94 | 1 in 200 |

- After 60 legendary finds in a row without XIII–XV, each next one gets 2% more chance of being XIII. A dry streak never lasts forever.
- The exact odds for your items are in the game, on the tiers tab of the mod window.

<img src="images/tiers-table.png" alt="The tiers tab with drop chances" width="100%">

<img src="images/h-sets.png" alt="Forty-five sets" width="100%">

Each set has nine items: weapon, helmet, armour, gloves, belt, boots, amulet, ring and cloak, all with their own icons. Bonuses come for wearing 2, 4, 6 and 8 different pieces, and the last one usually changes how you play.

<img src="images/set-icons.png" alt="Items of eighteen sets" width="100%">

| Set | 2 pieces | 4 pieces |
|---|---|---|
| Grey Warden | +15% armour | 7% less damage taken while standing still, +7% health |
| Ashen King | +15% fire skill damage | +50% damage to burning enemies |
| Everfrost | +15% ice skill damage | +50% damage to chilled enemies |

The first three sets drop from item level 1, the last ones from 47. You can **call** the set you want on the sets tab, and then about every fifth legendary will belong to it.

<img src="images/set-item.png" alt="A tier XIII set item next to the one being worn" width="100%">

<img src="images/h-runes.png" alt="Runes and runewords" width="100%">

60 Babylonian runes drop from enemies: more often from elites, always from bosses. They are kept apart from the game's own runes and take no bag space. Three of a kind fuse into one of the next rank, and a rune you lack for a word can be carved for Sparks.

<img src="images/rune-icons.png" alt="All 60 runes" width="100%">

Two or more runes make a **runeword**, which goes onto a legendary item. There are 68 of them, from the simple Heat (+17% fire skill damage, +9% against burning enemies) to long ones worth building a whole outfit around. The full list is open from the start, and a button leaves only the words you already have the runes for.

<img src="images/runewords.png" alt="The runes tab" width="100%">

<img src="images/h-gems.png" alt="Fifty gems" width="100%">

50 gems, each with five qualities and [two to four properties](#new-in-05). Three of a kind turn into a better one, and a single gem can be cut for Sparks. They go into legendary items, come out for free, and an item broken down in the forge gives its gems back.

<img src="images/gem-icons.png" alt="All 50 gems" width="100%">

<img src="images/gems-tab.png" alt="The gems tab" width="100%">

<img src="images/h-heaven.png" alt="The Firmament" width="100%">

**200 more stars for every hero**: 14 shared branches and 6 paths of the hero's own. The Warrior has the Smith, the Berserker, the Guard, the Axe, the Warlord and the Mountain; the other four heroes have their own. Stars have three levels, and at the end of each branch waits a guiding star, which usually changes the fight itself and not just a number. Points come from floors, wins and feats, and you can move them around at any time for free.

<img src="images/h-cards.png" alt="Tower cards" width="100%">

On level-up you may now see **tower cards** among the skills, 131 in all: common, rare, exceptional and legendary. They last until the end of the run. On levels 10, 20, 30 and so on all three cards come from the tower. Reroll, ban and blessing work on them too.

<img src="images/cards.png" alt="Tower cards among the skills on level-up" width="100%">

- **Clockmaker**: every 5 seconds one of your skills fires by itself, and all skills are 18% faster.
- **Glass Heart**: +55% to all damage, but you take 8% more.
- **Game of Fate**: +3 rerolls and +2 blessings right now.
- **Stone Throne**: +55% damage while you stand still, and 22% less damage taken.

<img src="images/card-icons.png" alt="Card art" width="100%">

<img src="images/h-events.png" alt="Events" width="100%">

The first event comes around the second minute, then one every minute or two. If you have to walk to it, a pointer shows the way. Nine new ones:

| Event | What happens |
|---|---|
| Meteor shower | for 20 seconds rocks fall from the sky and hit the enemies below |
| Wandering merchant | a tent appears: one of three goods for the gold of this run |
| Duel of champions | three champions; beat them within a minute and a half for a rare card, items and runes |
| Cursed obelisk | a strong gift with a curse attached, you may refuse |
| Swarm | three times as many enemies, half as tough, and more experience for them |
| Starfall | five runes and gems drop next to you |
| Blood moon | angrier enemies, more elites, double gold and experience |
| Blessed circle | inside the circle you deal 40% more damage and heal |
| Golden trail | pick up all ten piles of gold, and the last one holds items |

<img src="images/event-meteors.png" alt="Meteor shower" width="100%">

<img src="images/event-moon.png" alt="Blood moon and the blessed circle" width="100%">

The five older events are still there: the Golden Wave, the Magnetic Storm, the Bounty Hunter, the Guarded Chest and the Altar of Choice with its eight deals.

## Everything else the mod adds

<img src="images/h-forge.png" alt="The Forge" width="100%">

No luck with drops? Raise the item yourself. Between runs the forge (F8) lifts an item's tier for **Sparks** and gold, always and without risk. Sparks come from runs, feats and breaking down spare items. The first step costs 6 Sparks, the last one 573.

- Tiers V, X and XV open **facets**: extra properties, each stronger than the one before. Don't like them? They can be rerolled.
- Every legendary belongs to one of eight **houses**: Marduk, Ishtar, Shamash, Sin, Adad, Nergal, Ea, Ninurta. Two, four and six items of one house give bonuses.
- **74 new legendary properties** join the loot. Hunger of the Abyss gives +0.5% to all damage for 10 seconds with every kill; Icy Verdict gives +40% damage to fully chilled enemies.

<img src="images/h-mutators.png" alt="Run modifiers" width="100%">

25 rules you switch on before a run for a bigger reward. Glass Soul: you hit one and a half times harder and take twice the damage, +40%. Hour of the Ox: you only see what is close to the hero, +25%. Wheel of Fortune: a random modifier from the list every minute. Several can be on at once; a lost run keeps half of the extra reward.

<img src="images/h-evolutions.png" alt="Skill evolutions" width="100%">

Each of the 24 active skills turns into something new at level 10 if its passive partner is levelled too. The Dagger becomes a fan of shuriken, Chain Lightning branches out to four more targets, the Phoenix comes back two more times. What goes with what is written right on the skill card.

<img src="images/h-feats.png" alt="Feats and the Journal" width="100%">

74 feats for battle, the tower, mastery, finds and the forge. They count by themselves and give Sparks and constellation points. The journal keeps your latest runs: damage by skill, time, finds.

<img src="images/h-comfort.png" alt="Comfort" width="100%">

- A damage meter in battle: which skill did how much.
- Run speed, item locks, property quality in percent, highlighting of good items, sorting.
- Less camera shake, fewer flashes and dimmer effects, short damage numbers.
- Favourite skills show up more often, unwanted ones can be removed.
- Almost everything can be tuned in the mod window: odds, difficulty, event pace, gold and experience.

## Keys

| Key | What it does |
|---|---|
| F8 | the mod window: forge, sets, runes, stars, settings |
| F7 | run speed |
| F6 | damage meter |
| F5 | minimap |
| L | lock the item under the cursor in the bag or stash |
| K | item highlighting in the bag or stash |

Keys can be changed in `BepInEx\config\babelforge.cfg`.

## Installation

1. Close the game.
2. Download `BabelForge-0.4.0.zip` from the [releases page](../../releases/latest) and unpack it anywhere.
3. Run `Install.cmd`. It finds the game in Steam, checks its version, backs up your saves and adds the BepInEx loader with the mod. The game's own files are not changed.
4. Start the game from Steam. The first start takes a minute or two: the loader prepares its files and downloads the Unity libraries from the BepInEx site once, so you need to be online.
5. Press **F8** in the game.

If the game is not found, point to it: `Install.cmd -GamePath "D:\Games\Tower of Babel"`.

To update, run `Install.cmd` from the new version: your progress and settings stay.

## Removal

Close the game and run `Uninstall.cmd`. The game folder goes back to what it was before. The mod's save stays in case you return; `Uninstall.cmd -RemoveProfile` removes it as well (a copy goes to `Documents\BabelForge`).

## Good to know

- Windows, the Steam version of the game, **1.1.1**. If the game updates, the installer tells you so and installs nothing until a new version of the mod is out.
- **A separate save.** On the first start the mod copies your progress into its own profile and plays there from then on. Your regular save stays as it was.
- **Leaderboards and achievements.** With the mod installed, results are not sent to the leaderboards. In the separate profile Steam achievements are not given either.
- If you only want the comfort features, switch the mode on the last tab of the mod window: the mod then uses your regular save and leaves the balance alone.
- **Balance** is measured with one yardstick: every card, gem, word and set is compared with what the game itself drops. In live play it has been checked on the middle floors. If something feels too strong or too weak on high ones, tell me in [Issues](../../issues), and meanwhile adjust it with a slider in the mod window.
- This is a fan mod. The developers of the game did not make it and have not checked it.

## License

[MIT](LICENSE). The release archive also contains BepInEx and its libraries under their own licenses (see `THIRD-PARTY-NOTICES.md` inside). Tower of Babel: Survivors of Chaos belongs to its developers; the archive contains no game files.

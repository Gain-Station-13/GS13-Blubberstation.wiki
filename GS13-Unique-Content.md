This page is dedicated to storing the information regarding content that is unique to our server.

# Table of Contents <!-- omit from toc -->

- [Weight gain mechanics + dynamic sprite changes](#weight-gain-mechanics--dynamic-sprite-changes)
- [BFI system](#bfi-system)
  - [Real and Permanent fatness](#real-and-permanent-fatness)
  - [Weight stages](#weight-stages)
- [Fullness mechanics](#fullness-mechanics)
- [Hunger mechanics](#hunger-mechanics)
- [Muscle mechanics](#muscle-mechanics)
- [Weight scales](#weight-scales)
- [Weight analyzer](#weight-analyzer)
- [GATO Corp reskin](#gato-corp-reskin)
- [Calorite material + buildable calorite objects](#calorite-material--buildable-calorite-objects)
- [NutriTech Weapons / NutriTech Tools Node](#nutritech-weapons--nutritech-tools-node)
- [Fattening weaponry](#fattening-weaponry)
  - [Fatoray Pistol / Fatoray Cannon](#fatoray-pistol--fatoray-cannon)
  - [AL-T-Ray](#al-t-ray)
    - [AL-T-Ray: Metabolism](#al-t-ray-metabolism)
    - [AL-T-Ray: Reverse](#al-t-ray-reverse)
  - [The Caloray](#the-caloray)
  - [Calorite Whip](#calorite-whip)
  - [Galbanic Whip](#galbanic-whip)
  - [Calorite hammer](#calorite-hammer)
  - [Galbanic Hammer](#galbanic-hammer)
  - [Calorite Pen](#calorite-pen)
- [Chemicals and reagents](#chemicals-and-reagents)
  - [Lipoifier](#lipoifier)
  - [Galbanic Compound](#galbanic-compound)
  - [Macerinic Solution](#macerinic-solution)
  - [Micro calorite](#micro-calorite)
  - [Fizulphite](#fizulphite)
  - [Extilphite](#extilphite)
  - [Appetite stimulant](#appetite-stimulant)
  - [Adipoluri](#adipoluri)
  - [Drinks: Oily Oaf, Glyphid Slammer, Belly Bloats, Snakebite, Blobby Marry, Fruit Tea, Heavy Cafe.](#drinks-oily-oaf-glyphid-slammer-belly-bloats-snakebite-blobby-marry-fruit-tea-heavy-cafe)
  - [Starshine drinks](#starshine-drinks)
- [Micro Calorite Poisoning](#micro-calorite-poisoning)
- [Calorite collar](#calorite-collar)
- [Gym equipment](#gym-equipment)
- [New cosmetic cyborg hulls](#new-cosmetic-cyborg-hulls)
- [Chaos events: Snack Attack, Dessert Infestation, Lipoifier Ventclog](#chaos-events-snack-attack-dessert-infestation-lipoifier-ventclog)
- [Character traits: Weak Legs / Strong Legs](#character-traits-weak-legs--strong-legs)
- [Emotes: \*belch , \*burp, \*gurgle](#emotes-belch--burp-gurgle)
- [Bluespace belts](#bluespace-belts)
  - [Bluespace Belt](#bluespace-belt)
  - [Primitive Bluespace Belt](#primitive-bluespace-belt)
- [Modular clothing](#modular-clothing)
- [Helplessness mechanics](#helplessness-mechanics)
    - [Helplessness prefs](#helplessness-prefs)
    - [Helplessness quirks](#helplessness-quirks)
  - [Types of helplessness mechanics](#types-of-helplessness-mechanics)
    - [Immobility](#immobility)
    - [Clumsy](#clumsy)
    - [Nearsighted](#nearsighted)
    - [Lowered FOV](#lowered-fov)
    - [Hidden face](#hidden-face)
    - [Mute](#mute)
    - [Immobile arms](#immobile-arms)
    - [Jumpsuit bursting](#jumpsuit-bursting)
    - [Miscellaneous clothing bursting](#miscellaneous-clothing-bursting)
    - [Belt bursting](#belt-bursting)
    - [Back clothing bursting](#back-clothing-bursting)
    - [No buckle](#no-buckle)
    - [Chair breaking](#chair-breaking)
    - [No neckwear](#no-neckwear)
    - [Door stuckage](#door-stuckage)
    - [Lisping](#lisping)
    - [Waddling](#waddling)
    - [Stomping](#stomping)
- [Feeding and milking machines](#feeding-and-milking-machines)
    - [Feeding tube](#feeding-tube)
    - [Plumbing compatible feeding tube](#plumbing-compatible-feeding-tube)
    - [Plumbing compatible milking machine](#plumbing-compatible-milking-machine)
- [Milking mechanics](#milking-mechanics)
- [Viruses](#viruses)
  - [Weight gain virus](#weight-gain-virus)
  - [Blueberry virus](#blueberry-virus)
- [Unique Locations](#unique-locations)
  - [Lavaland and space ruins](#lavaland-and-space-ruins)
  - [Xenoarch](#xenoarch)
  - [Candyland](#candyland)
- [Cursed calorite fountain](#cursed-calorite-fountain)
- [Feeder mobs](#feeder-mobs)
  - [Chocolate slimes](#chocolate-slimes)
  - [Creambeasts](#creambeasts)
  - [Magehands](#magehands)
  - [Calorite slimes](#calorite-slimes)
- [Xenobio Calorite slimes](#xenobio-calorite-slimes)
  - [Calorite slime extract](#calorite-slime-extract)
  - [Calorite slime crossbreads](#calorite-slime-crossbreads)
- [Botany plants](#botany-plants)
  - [Adipolipus / Lipo fruit](#adipolipus--lipo-fruit)
  - [Milk melons](#milk-melons)
- [Water sponge quirk](#water-sponge-quirk)
- [Extreme weight gain mechanics (XWG)](#extreme-weight-gain-mechanics-xwg)
- [Feeder cyborg modules](#feeder-cyborg-modules)
- [Fat fang mutation](#fat-fang-mutation)
- [Trait: Metal Cruncher](#trait-metal-cruncher)
- [Fatness infrared sensor](#fatness-infrared-sensor)
- [Weight gain nanites](#weight-gain-nanites)
- [Milkshakes](#milkshakes)
- [Fattening atmos gasses](#fattening-atmos-gasses)
  - [Lipoifium](#lipoifium)
  - [Galbanium](#galbanium)
  - [Crystallizers lipoifium solidification](#crystallizers-lipoifium-solidification)
- [Artifact: Memento Calori](#artifact-memento-calori)
- [Fattening spell](#fattening-spell)
- [Airlock weight control](#airlock-weight-control)


# Mechanics <!-- omit from toc -->

## Weight gain mechanics + dynamic sprite changes

Player's character can gain / lose weight dependant on things such as nutrition or other factors (such as items, chemicals and such). Their sprite will change accordingly to their weight.

The system features 10 different stages of weight, which will gradually slow down the character. Body parts with dynamic sprites available: belly, breasts, butt.

Weight gain mechanics apply to anyone who has opted into proper preferences in Character Customization menu. Player must also turn on proper body parts to their liking in the Character Customization screen.

## BFI system

Weight is measured in terms of Body Fat Index, or BFI for short. It is a numerical value determining how fat someone is, and it is independant of factors such as body height or muscles. 2 people with a BFI of 840 will both be obese to the same extent, even if their masses are drastically different due to their biological differences. 

### Real and Permanent fatness

Fatness is separated into 2 main components, real and Permanent (perma for short) fatness. Real fatness is the fatness you will be interacting with most of the time; it is obtainable by eating, and the vast majority of WG related items increase or decrease it. It can also be lost using gym equipment. Perma fatness is comparatively rarer and more severe - it can only be obtained from a handful of sources, and likewise the only way to lose it is by using a special chemical called the Macerinic Compound. It also cannot be hidden with bluespace belts.

### Weight stages

Below are listed the available weight stages in the game, as well as the BFI thresholds to which they correspond:

1. Rounded - 150 BFI
2. Fat - 300 BFI
3. Very fat - 450 BFI
4. Obese - 600 BFI
5. Morbidly obese - 890 BFI
6. Extremely obese - 1480 BFI
7. Barely mobile - 2100 BFI
8. Immobile - 2950 BFI
9. Fatty blob - 4430 BFI

## Fullness mechanics

Player's character can gain or lose fullness, which will affect their capability and speed of eating meals. The system features 3 different stages of fullness.

**How can the content be obtained?**

Fullness can be primarily increased by drinking a lot of liquids.

<!-- Fullness is slowly lost overtime, but can  be also lost quickly by using `*belch` , `*burp` or `*bellyrub` emotes, or using chemical Extilphite. -->

## Hunger mechanics

Coming with contact with certain chemicals or obtaining certain status effects will cause the buildup of "hunger" in player characters. While they will not receive any debuffs, their fullness bar will be depleting faster than normal, however their actual nutrition will remain unaffected.

**How can the content be obtained?**

Consuming chemicals like micro calorite, appetite stimulant, or obtaining micro calorite poisoning.

## Muscle mechanics

Players can build up muscles, which decrease the slowdown obtained from high weights, as well as delaying the offset of weight induced immobility.

**How can the content be obtained?**

By exercising on gym equipment. Muscles are obtained faster when the player has fatness to burn through.

## Weight scales

Craftable scales which can be used to check the player's weight, fatness values, types of current fatness, muscle values and weight/muscle gain/loss speeds. There are 3 types of scales available: a simple, breakable weighing scale, a larger and unbreakable plasteel scale, and a more advanced HEF-T scale.

The simple scale can be crafted from 3 iron sheets in hand, and it simply displays the players weight information. It can also be found in various places across the station, most notably medbay. It will break when the person stepping on it exceeds 1000 lbs.

The plasteel scale can be crafted from 3 plasteel sheets in hand. It takes up 2 tiles, both of which can be used to track the targets weight. It will not break no matter the weight of the person standing on it.

The HEF-T scale is a machine that must be crafted from a machine frame and a circuitboard. It only differs from the default scales by saying flavor messages and changing its icon depending on the weight of the person that stands on it. It will not break no matter the weight of the person standing on it.

## Weight analyzer

A handheld device that can measure someone's weight in the same way a normal scale would. Can be obtained from any protolathe after the "Biological Scan" techweb node is researched.

## GATO Corp reskin

Due to the setting and lore, most instances of NT or other corporations that are responsible for supplying the station, have been reskinned into GATO, either directly or just by logos and colors.

These changes are also reflected by small flavoring like items, vendors, posters, meals and similar.

**How can the content be obtained?**

Anywhere, mostly on stations.

Lore: [GATO Industrial Concern](https://github.com/Gain-Station-13/GS13-Blubberstation/wiki/GATO-Lore)

## Calorite material + buildable calorite objects

Calorite is a valuable and rare material that is capable of rapidly increasing a character's fatness, usually via contact. It usually takes the form of a colorful orange ore. It's also an important material when crafting items such as Fatorays, AL-T-Rays or other objects from Nutri-Tech research nodes.

**How can the content be obtained?**

Can be mined in Lavaland locations. It is also obtainable from the crystallizer's [lipoifium formation](#crystallizers-lipoifium-solidification).

When smelted calorite sheets are used in hand, they can also be used to make various items, such as floors, doors or statues. Can also be used to make walls.

## NutriTech Weapons / NutriTech Tools Node

Nutri-Tech research nodes are Science nodes that allow items such as fatorays, AL-T-Rays and similar to be crafted via appropriate protolathes.

**How can the content be obtained?**

To unlock a NutriTech node, a "raygun scrap" item must be found, then put into the Destructive Analyzer. The scrap must be destroyed to be analyzed, afterwards the tech should pop up in research screen.

Raygun scraps can be found in maintenance loot or various other locations in lavaland or space.

## Fattening weaponry

### Fatoray Pistol / Fatoray Cannon

Fatoray weapons utilize a laser lens made with calorite to fire projectiles that fatten anyone hit by them.

Fatoray projectiles can also be reflected by reflectors or titanium walls.

Can be made in protolathes after unlocking NutriTech Weapons node, while stronger (black-colored) fatoray variants are also obtainable via ghost roles, some lavaland / space ruins, or lavaland tendril loot.

### AL-T-Ray

AL-T-Ray weapons are used to alter a character's weight gain or weight loss rate. Can be made in protolathe after unlocking NutriTech Weapons node.

#### AL-T-Ray: Metabolism

Has several changeable modes, that can slow & speed up weight gain and weight loss at whoever it's shot at.

#### AL-T-Ray: Reverse 

Reverses the weight loss rate of the target upon each hit, IE. 50% weight loss rate will become -50% upon first hit, then 50% upon the next, etc.

### The Caloray

A repurposed beam medigun, this weapon has a fattening and thinning mode. Upon firing on a target, it creates a beam to the target that either fattens them up or makes them thinner, depending on the mode. It uses an internal power cell to operate: on fattening mode, the cell is used up. On thinning mode, the cell is recharged. Can be made in protolathe after unlocking NutriTech Weapons node.

### Calorite Whip

A curator's whip, which disarms their target as well as fattens them up. Can be obtained from various Xenoarch and calorite related ruins, tendril chests, traitor uplink or OPFOR store.

### Galbanic Whip

A curator's whip, which disarms their target as well as causes them to gain perma weight. Can be obtained from various Xenoarch and calorite related ruins, tendril chests, traitor uplink or OPFOR store.

### Calorite hammer

A hammer which upon hitting a target will cause them to gain weight. Can be obtained from various Xenoarch and calorite related ruins, tendril chests, traitor uplink or OPFOR store.

### Galbanic Hammer

A hammer which upon hitting a target will cause them to gain perma weight. Can be obtained from various Xenoarch and calorite related ruins, tendril chests, traitor uplink or OPFOR store.

### Calorite Pen
A novelty pen with its tip made out of calorite. Functions as a normal pen, but upon stabbing it will add a small amount of calorite poisoning. Obtainable from cargo console or the loadout.

There is also a "Syndicate" variant called "Nefarious Calorite Pen". It has a much larger calorite poisoning gain rate, and also does some perma-fattening damage. Obtainable from traitor uplink, OPFOR store and some xenoarch ruins.

## Chemicals and reagents

### Lipoifier

Chemical that's capable of rapidly increasing a player character's fatness, without increasing nutrition.

Can be created by mixing:

- 1u caramel
- 1u corn oil
- 1u synthflesh

### Galbanic Compound

Chemical that increases players' fatness even faster than lipoifier, while also causing them to obtain perma fatness.

Can be created by mixing:

- 1u lipoifier
- 1u pententic acid
- 1u iron

The reaction occurs above 700 kelvin, and explodes at 755 kelvin. Maximum reaction rate is obtained at 740 kelvin. Minimum pH is 2, while the maximum pH is 3.5. The reaction is endothermic, and the pH goes up as the reaction occurs.

### Macerinic Solution

A chemical that rapidly reduces players' weight, and one of the few objects capable of removing perma fatness. Does not poison the player when used at 0 fatness.

Can be created by mixing:

- 1u lipolicide
- 1u ammonia
- 1u oxygen

The reaction occurs above 600 kelvin, and explodes at 700 kelvin. Maximum reaction rate is obtained at 650 kelvin. Minimum pH is 10, while the maximum is 11.5. The reaction is endothermic, and the pH goes down as the reaction occurs.

### Micro calorite

Grinded shards of calorite, these digest very slowly as well as cause a buildup of micro calorite poisoning. Micro calorite itself causes the target to feel increased hunger, as well as increases their weight gain rate while reducing weight loss rate. At 100u OD threshold, the WG and WL loss rates increase/decrease, along with the effect of passive weight gain. Metabolizes very slowly.

Can be obtained by grinding or consuming calorite.

### Fizulphite

Causes the player character's speech to become much harder to 
understand by making it seem as if they're belching. The belch
speech slowly disappears over time.

Can be created by mixing:

- 1u sugar
- 1u nitrogen
- 3u oxygen

It's also found in Fizz Wizz soda in GATO soda vending machine.

### Extilphite

Soothes player character's stomach, by rapidly reducing fullness. Also rapidly purges the "belch speech" caused by Fizulphite.

Can be created by mixing:

- 1u sugar
- 2u hydrogen
- 2u carbon

It's also found in Sooth Seltz soda in GATO soda vending machine.

### Appetite stimulant

A chemical which will drastically increase the hunger of a player that ingests it.

Can be obtained via growing Munchies Weed, which can be obtained by mutating cannabis / weed in hydroponics.

### Adipoluri

A chemical which heals people, more effective the fatter a person is. It also slightly fattens the person when they are touched or hugged.

Recipe:
- 1u Granibitaluri
- 1u Corn Oil

### Drinks: Oily Oaf, Glyphid Slammer, Belly Bloats, Snakebite, Blobby Marry, Fruit Tea, Heavy Cafe

Special drinks that can be made by a bartender. Most of them have very high nutritional value.

The recipes are found inside the "Blubbery Bartender" data pad, which is found inside the bartender's closet, or in maintenance (data pad may be currently broken).

### Starshine drinks

Soft drinks that make you shine the same color as the soda. Can be purchased at their unique vending machine, or by mixing:
- 1u soda water
- 1u sugar
- 1u berry juice (nova) / 1u lemon juice (yellow dwarf) / 1u orange juice (orange giant)

Additionally, there is a premium fourth flavor, neutron. It offers the same shining property as the others, however it is slightly addictive and drinking more than 100u can cause a "benign" overdose. The overdose causes your character to start producing more starshine neutron from their breasts, vagina and testicles, if they have any. It can be bought at the vending machine in the premium section, or by mixing:
- 1u soda water
- 1u sugar
- 1u bluespace dust

## Micro Calorite Poisoning

A long lasting effect that persists between rounds, micro calorite poisoning slowly builds up as the player digests micro calorite, and provides various effects depending on its severity. It decreases very slowly over time, and persists between rounds. It can also be removed by being fired at by fatorays (and only fatorays).

Effects and thresholds:

- Above 0.1%: Increases weight gain and decreases weight loss rate, while also increasing hunger.
- Above 30%: Players stomach periodically gurgles on its own.
- Above 40%: If the player character had the fat aversion quirk, it is removed for the duration of the round.
- Above 50%: Provides a mood debuff to the player whenever they aren't at very high nutrition values.
- Above 70%: If the player character didn't have the fat affinity quirk, it is added for the duration of the round.
- Above 80%: The mood debuffs from the 50% threshold require even higher nutritional values to not trigger, and a movement speed debuff is applied.
- Above 90%: The player starts slowly gaining weight passively.
- Above 97%: The player starts slowly gaining perma fatness passively.

The stage of micro calorite poisoning can be viewed through health analyzers, with the regular ones providing an estimation of it, while the advanced ones give the actual percentage.

## Calorite collar

Calorite collar increases the wearer's weight gain rate by 50%. It can be crafted with a regular pet collar and calorite in the crafting menu, or printed out from lathes after the Nutri-Tech Tools node has been researched. It is also available at some off-station locations.

## Gym equipment

Gym equipment allows players to lose weight after interacting with it, as well as increasing muscle mass.

Current available gym equipment: weight rack, punching bag, treadmill, dumbells.

**How can the content be obtained?**

Most gym equipment is found near station dorms, but there's also a set available in Xenoarcheology Lavaland station. Most of it cannot be crafted.

## New cosmetic cyborg hulls

New hulls for cyborgs. Each department gets 1 variant of "fatty" hull.

**How can the content be obtained?**

Can be chosen by a cyborg when choosing their module.

## Chaos events: Snack Attack, Dessert Infestation, Lipoifier Ventclog 

[CONTENT CURRENTLY MISSING]

Extra events that happen during the round.

- Snack Attack: Shuttle loan event. Fills the cargo shuttle with slimes.
- Dessert Infestation: Spawns several slimes in a random station spot.
- Lipoifier Ventclog: Scrubbers produce clouds of lipoifier for a while.

**How can the content be obtained?**

Can happen randomly during the round, depending on how many players are in the round and the storyteller settings.

## Character traits: Weak Legs / Strong Legs

These quirks will increase of decrease the speed penalty from gaining weight.

**How can the content be obtained?**

Can be chosen in trait menu, in character customization.

## Emotes: *belch , *burp, *gurgle

Extra emotes that produce sound. Belch and Burp remove a small amount of fullness.

**How can the content be obtained?**

Can be used like any other emotes (by typing it into 'say' verb with an * at the beginning.)

## Bluespace belts

Two belts capable of hiding a character's fatness, as long as it's worn.

### Bluespace Belt

The normal bluespace belt, when worn, will always reduce all of a character's normal fatness to 0. As soon as it's removed, the old weight returns to where it was at. Amount of weight hidden by the belt is adjustable. The belt cannot hide permanent weight.

### Primitive Bluespace Belt

The primitive bluespace belt hides at most 3440 BFI of normal fatness. It cannot be adjusted, and requires power cells to operate. It can also be EMP'ed, disabling it for a short amount of time.

**How can the content be obtained?**

The regular BS belt can be made by a protolathe after unlocking NutriTech Tools node. The Primitive BS belt can be equipped from the loadout menu, as well as from science and medbay protolathes if the `Medbay equipment` techweb node is researched.

## Modular clothing

Certain pieces of clothing are capable of adjusting their appearance based on their user's weight.

Modular clothing can be recognized by "(Modular)" at the end of their names.

**How can the content be obtained?**

Can be found in clothing vendors, as well as character loadouts.

All modular clothing can be identified by the presence of `(modular)` at the end of their name.

## Helplessness mechanics

Player can select helplessness mechanics, which will provide various disabilities to the player based on how fat they are. They are separated into 2 separate types: Helplessness **prefs** and helplessness **quirks**.

#### Helplessness prefs

Helplessness prefs can be obtained through the `WG preferences` tab of the character creator. You will be able to select the BFI amounts at which various helplessness mechanics trigger. These are updated dynamically throughout the rounds, so at any moment you can decide to opt in or out of any mechanics you choose. You will pick those if you prefer RP over mechanical gameplay, as you can enable and disable them at will to fit your RP purposes.

#### Helplessness quirks

Obtained through the `quirks and personality` tab of the character creator, Helplessness quirks have the same mechanics as Helplessness prefs. The key difference lies in flexibility: Once selected, helplessness quirks are set to trigger at unchangeable weight thresholds, and they cannot be easily enabled or disabled during the course of a round. You will pick those if you are interested in mechanical aspects of weight, as these are meant to be used as a way for other players to reliably hinder your character.

Another important feature of helplessness quirks is that each of them applies a hidden `UNIVERSAL_GAINER` trait onto a character which has at least one of them. This trait will lock your character into all forms of WG, as well as lock your weight gain and lose rates to be at least 0.2 and at most 0.5 respectively.

### Types of helplessness mechanics

#### Immobility

When a weight threshold is met, your character will become incapable of movement. When used as a helplessness quirk, having the `weak legs` or `strong legs` traits will set the threshold at a lower/higher weight respectively.

#### Clumsy

When a weight threshold is met, your character will be given the clumsy trait, making it much harder for you to manipulate objects.

#### Nearsighted

When a weight threshold is met, your character will obtain the `nearsighted` trait.

#### Lowered FOV

When a weight threshold is met, your character's FOV will be reduced. This mechanic has 2 thresholds, and reaching the second one will reduce the FOV further.

#### Hidden face

When a weight threshold is met, the face of your character will be hidden, making their identity hidden from afar.

#### Mute

When a weight threshold is met, your character will become incapable of speaking.

#### Immobile arms

When a weight threshold is met, your character will become incapable of using their arms.

#### Jumpsuit bursting

When a weight threshold is met, your character will become unable to wear any clothing in the uniform slot, and any clothing that they are already wearing will become instantly unequiped.

Note, this does not affect clothing that goes on the overwear slot.

#### Miscellaneous clothing bursting

When a weight threshold is met, your character will become unable to wear anything in the overwear, boots and gloves slot, and any clothing in those slots they are currently wearing will become instantly unequipped.

#### Belt bursting

When a weight threshold is met, your character will become unable to wear anything in the belt slot, and any belts they are currently wearing will be instantly unequipped.

The exception here are the bluespace belts. The regular one can be put on regardless of this preference setting, while the primitive one can be worn up to a weight that's 2 times its trigger threshold.

#### Back clothing bursting

When a weight threshold is met, your character will become unable to wear anything in the backpack slot, and any items already equipped there will be instantly unequipped.

#### No buckle

When a weight threshold is met, your character will become unable to be buckled to chairs.

#### Chair breaking

When a weight threshold is met, your character will break any chair they try to buckle themselves to. They will also break chairs if they are already sitting on them, and then go over the threshold.

#### No neckwear

When a weight threshold is met, your character will become unable to wear anything in their neckwear slot, and any items already equipped there will be instantly unequipped.

#### Door stuckage

When a weight threshold is met, your character has a chance to get stuck in any airlock they pass through.

#### Lisping

When a weight threshold is met, your character's speech becomes harder to understand.

#### Waddling

When a weight threshold is met, your character starts waddling.

#### Stomping

When a weight threshold is met, your character's step sound becomes heavier.

#### Thick fingers

When a weight threshold is met, your character becomes able to use certain types of item, mainly guns.

## Feeding and milking machines

There are 2 types of feeding machines and one custom type of milking machine.

#### Feeding tube

A small, pullable machine that when attached to someone will pump the contents of its internal beaker into the stomach of the connected person. It also comes equipped with a portable blender, which can (only) grind food into reagents.

#### Plumbing compatible feeding tube

Much like the normal feeding tube, except this one replaces the internal beaker with the ability to connect to plumbing machines, in order to feed someone with industrial amounts of reagents.

#### Plumbing compatible milking machine

A machine that when connected to someone, will drain the produce created by their breasts and supply it to the connected plumbing network.

## Milking mechanics

Players can have their breasts lactate, and they are given the option to select the reagent they want their breasts to produce. In the interaction menu, players are then able to drink the breast produce from other players themselves, as well as feed other players.

## Viruses

### Weight gain virus

A symptom of a virus that will periodically fatten whoever is infected by it.

Can be made in virology as a level 6 symptom. 

Level 6 symptoms can be developed by either virus plasma (1u plasma + 1u virus food), which develops only level 6 symptoms, or decaying uranium gel (1u virus food + 1u uranium), which develops level 6 and 7 symptoms.

### Blueberry virus

A symptom of a virus that will periodically produce blueberry juice inside a person, gradually immobilizing them.

The infected person can be juiced using a container, such as a beaker. When all of the juice is removed from the infected, the virus disappears.

At 999u of juice, the infected person will gain the Permaberry trait.

Can be made in virology as a level 7 symptom. 

Level 7 symptoms are developed with decaying uranium gel (1u virus food + 1u uranium), which makes a virus develop either level 6 or level 7 symptoms, or through unstable uranium gel (1u virus plasma + 5u uranium),  which only develops level 7 symptoms.

## Unique Locations

### Lavaland and space ruins

Available custom ruins in Lavaland: Blueberry Shrine, Candyland Pocket (2 variants), Calorite Shrine (2 variants), Cow Barn.

Available custom ruins in Space: Calorite Forge, Space Candy Maze.

### Xenoarch

A new, 2 Z-level mining location. Provides QPads to teleport back to the station or the lavaland mining base. The upper level is fully functional, while the lower level is wrecked and can be rebuilt by players.

Xenoarch provides newer players with an easy place to obtain mining resources, and also contains a large variety of weight gain related content:

- 2 candyland areas, one on each Z-level
- Candyland research outpost
- Calorite research facility
- Donut factory
- Calorite temple

### Candyland

Small pockets or levels of candy-themed locations, with appropriately themed items and mobs. They spawn in some lavaland ruins, and xenoarch has 2 areas dedicated to the biome.

## Cursed calorite fountain

Upon interacting with the cursed calorite fountain, the affected character will gain a small amount of weight with each step they take.

The curse persists for 1000 steps. Can be purged with Holy Water.

**How can the content be obtained?**

Randomly spawned in some calorite-related locations or maps, like lavaland ruins or others. 

Guaranteed to spawn in some locations on Xenoarch level.

## Feeder mobs

Type of mobs that will attempt to chase and feed or fatten the player. They can spawn in various locations, most notably xenoarch and calorite/candyland related space/lavaland ruins.

Some of them are capable of shooting projectiles. Some of them are also more or less passive than the others.

### Chocolate slimes

Slimes made out of chocolate, they will attempt to feed the player when close to them. These are unrelated to the xenobiology slimes.

### Creambeasts

Beasts made out of cream, these will attempt to feed the player when close, and fire fattening projectiles when outside melee range.

### Magehands

Floating orange hands imbued with calorite energy, these will fatten the player when close.

### Calorite slimes

More about calorite slimes can be read [here](#xenobio-calorite-slimes).

A xenobiology compatible slime, these slimes upon latching onto a player will drain their nutrition to feed themselves, while fattening their host at the same time.

They can be obtained by adding 10u of lipoifier to a grey slime extract.

## Xenobio Calorite slimes

A new slime type obtainable in xenobiology by adding 10u of lipoifier to a grey slime extract. While these slimes attack monkeys normally, when presented with a player, they will latch onto then and drain their nutrition to feed themselves, while simultanously fattening their host. After being detached, they leave their host slimed, which will passively fatten them up if they're a player, or deal damage as normal if they're not.

### Calorite slime extract

The calorite slime extract only interacts with plasma. Upon being injected with 5u of it, it will turn it into 5u of lipoifier. It can also be activated by a slime person - the minor activation adds 5u of lipoifier to the bloodstream of the person activating it, with a cooldown of 6 seconds. The major activation causes another calorite slime to spawn, with a cooldown of 15 seconds.

### Calorite slime crossbreads

- Burning crossbreed - Expels a lipoifier cloud in a 7 tile radius.
- Regenerative crossbreed - Fully heals the target and fattens them up by 50 BFI, which is unaffected by weight gain modifiers.
- Stabilized crossbreed - Passively fattens up the user by 3 BFI every 2 seconds (or 1.5 BFI every second).
- Industrial crossbreed - Produces edible random food and drink items.
- Charged crossbreed - Produces an expansion potion, which raises both weight loss and weight gain rate by 0.5 (additive).
- Chilling crossbreed - Creates a piece of calorite ore.
- Consuming crossbreed - Creates 5 calorite slime cookies - these cookies are safe to eat and provide immense nutritional value.

Reproductive, Self-Sustaining, Recurring, and Prismatic work the same as normal extracts do.

## Botany plants

### Adipolipus / Lipo fruit

Adipolipus is the only plant that naturally produces lipoifier. It can be obtained by breaking apart rocks in xenoarch, as well as as a guaranteed reward from xenoarcheology machines.

### Milk melons

Melons which produce milk. Can be obtained by mutating melons.

## Water sponge quirk

A special quirk which causes the user to absorb water and turn it into temporary fatness, essentially bloating them. Can be obtained in the character creation menu in the quirk section.

## Extreme weight gain mechanics (XWG)

By enabling the XWG option in the character settings, when the player's weight exceeds 3440 BFI, their sprite size will start increasing. This increase is capped to 200% in most places, but can go up to 600% in certain spots like maints and the dormitories.

## Feeder cyborg modules

These modules can be installed into any cyborg, giving access to  a fatoray, a feeding tube or a weight analyzer.

The borg weight analyzer will give the borg the handheld weight analyzer, as well as give them the ability to see the targets weight upon examine. Additionaly, the AI comes with this ability by default (but not when controlling borg shells).

The feeding tube can be upgraded, and there exists a hacked syndicate variant which provides more reagents.

Can be produced via robotics lathe, after researching Nutri-Tech Weapons or Tools node.

The hacked feeding tube can be obtained via an uplink or OPFOR request.

## Fat fang mutation

Fat Fang is a mutation that can be activated in any character. It can be randomly found as a mutation via Genetics. It gives an ability to 'nibble' people, to inject a small dose of lipoifier in their system.

If a person is grabbed and then bitten, they will be continously pumped full of lipoifier (going up to 75u) before going on a cooldown.

## Trait: Metal Cruncher

Allows a character to ingest and gain nutrition from resources (such as uranium, gold, calorite, steel, glass etc.). Can be chosen in quirk tab of the character customization screen.

## Fatness infrared sensor

Emits a visible or invisible beam and is triggered when the beam is interrupted. This one checks if the person tripping it is above or below a certain level of fatness. Available in autolathe and circuit printer.

## Weight gain nanites

B.W.O.M.F. - Body Widening Operation for Mass Fattening: Nanites remain on standby, massively increasing the host's mass on trigger. Can be researched and manually uploaded with a nanite chamber or by syncing with a cloud that has the program.

## Milkshakes

Comes in vanilla and chocolate flavors. A plain vanilla milkshake is made with 1u of Milk, Cream and vanilla. A Chocolate Milkshake is made with 1u of Chocolate Milk, Cream and Cocoa.

## Fattening atmos gasses

### Lipoifium

Atmospherics gas that increases the fatness of anyone who breathes it. The more moles inhaled, the faster the growth. Obtainable by mixing equal parts plasma and tritium below 100 kelvin, the lower the temperature the better.

Bloat Censer (purchased in cargo) will also slowly produce this gas.

### Galbanium

Enriched Lipoifium, Galbanium will increase the inhaler's perma fatness, without increasing their normal fatness. It increases perma fatness at half the rate Lipoifium increases regular fatness. It can be obtained by mixing Lipoifium and BZ above 5 000 kelvin, the rate of the reaction increasing up until the maximum at 10 000 kelvin.

### Crystallizers lipoifium solidification

In the atmos crystallizer, lipoifium can be mixed with other gasses to create [calorite sheets](#calorite-material--buildable-calorite-objects). The reaction requires 150 moles of lipoifium, as well as 50 moles each of nitrogen, oxygen and water vapor, and occurs in temperatures between 600-1800 kelvin. The reaction is endothermic (it cools down as it occurs).

## Artifact: Memento Calori

A special necklace that can be obtained from the candyland areas in xenoarch, upon equipment and activation the Memento Calori will instantly completely thin out the user, hiding both real and permanent fatness. However, all weight gained/lost when wearing it is still tracked, and when it is unequipped, the user will gain 600 real and permanent BFI.

## Fattening spell

Spell which increases the target's weight by a set amount. It can be obtained by using the "Book of fattening", which is obtainable either through researching strange rocks in xenoarch, or from lavaland loot chests.

## Airlock weight control

Airlocks can be configured to block people depending on their BFI level. This can be accomplished either by right clicking them with a multitool, or accessing them through the AI/cyborg door control panel. The threshold can be set to block people who are above, or below a certain BFI. There is also a single wire in the airlocks responsible for controlling the airlocks: pulsing it switches the check on and off, while cutting the wire resets and disables the check.

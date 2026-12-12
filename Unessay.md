# Adventures in Topic Modeling: A D&D (2024) One Shot

Designed for a party of 4 level 4 adventurers in Dungeons and Dragons 5e (2024)

## The Beginning
Like all Dungeons and Dragons one-shots, we start in a tavern.
Our heroes, a collection of museum workers from across the land, sit in the Model's Topic tavern in the city of Git. The tavern is warmly lit with candles and a hearth which crackles merrily. A dozen booths line the edges under frosted windows. Another dozen or so tables are scattered throughout with two plush two rocking chairs by the fire. Above the hearth is a painting of a vaguely pill shaped being with goggles, hair around the sides of his head and a beard in a suit. Inscribed below is the name Dr. Graham. 

The conference you all attended focused on policy. How to take care of a collection and what the collection means to the groups you are representing. It was a fine conference. The topic of the United Natures Declaration on the Rights of Indigenous Creatures was discussed. The humans of  Winnipek of course advocated for the usage of the term "peoples" but were overruled by the much larger factions of elves, dwarfs, tieflings, halflings and gnomes who preferred the term creatures as it is more universal and does not advantage one group over another. Many of you come from larger museums across the continent including Ingenium, the Taldor'i Museum of Digital History, and the Orcish Museum of Civilization, and the Taldor'i Museum of the Underdark.

As you discuss the conference over a pint of your liquid of choice a low buzzing ripples through the room. You begin to feel drowsy.

Please make a constitution saving throw DC 18. Anyone who fails passes out. Those who succeed are overtaken by a sudden bright light. The light is so strong you swear it is the colour of Graham crackers. Then darkness. The tavern is warmly lit with candles and a hearth which crackles merrily. A dozen booths line the edges under frosted windows. Another dozen or so tables are scattered through out with two plush two rocking chairs by the fire. Above the hearth is a painting of a vaguely pill shaped being with goggles, hair around the sides of his head and a beard in a suit. Inscribed below is the name Dr. Graham. 
		The reason for the repetition is because when you do modelling there is a fair amount of repetition in terms of running the algorithm multiple times. However, the smaller adjustments are like when you decide how many of the most common words to cut our or the number of iterations.

Make a perception check. __DC 15__. Those who did not pass out get advantage.
On _failed_ check you notice you are in the same pub.
On a __success__ you are able to glean the following details:
1. Dr. Graham is looking quizzically at your group and furrows his brow.
2. The door to the basement is open.
__DC 20__
 3. You see a number of buckets around the room.

As your group starts to discuss what to do next the painting calls to you.

"Excuse me young adventurers" says Dr. Graham. "I am in need of your assistance. See my academic rivals have trapped my soul in this painting and I cannot teach my students and promote the benefits of learning from failure at the upcoming Humanities conference from this pub! Please, can you break this curse?" 

## Encounter 1: Collect the policies and turn them into text files.

This part requires a bit of set up and is less focused on game mechanics and more using the space you live in. Basically, create a scavenger hunt in your home which will force players to think about the "sources" they are gathering.

Dr. Graham's Instructions
1. "First find me four books whose title would benefit from having 'in you pants' as its suffix."
2. Gather four spices that are nicest 
3. Bring me three objects that start with the first letter of your name.
4. Write down a list of six four digit numbers
---
Side Note: What does this do:
- invites serendipity, joy, and a sense of play
- Players will then have a number of objects they will classify which will impact which monster(s) they end up fighting
---
While collecting the policies players find a book in Halfling. If a player in your party speaks Halfling you will be able to read the title. If not, the wizard can cast "Comprehend Languages" as a ritual.

In the book you find:
		An explanation of what topic modelling is:
		Topic modelling is a text mining method. It organizes raw texts into semantic groups (linguistic meaning). It is "a method for finding and tracing clusters of words (called 'topics' in shorthand) in large bodies of texts." A topic is recurring pattern of co-occuring words. This is statistical. The algorithm arranges the words to reveal themes in a corpus, how the themes are connected and how they change over time. 
		Hopefully these groups that are created will match your intuition. This is solely quantitative. This is about patterns and not meanings. Your decisions matter in how you choose to sort your corpus.
		The book was written by Eliza Spence and was inscribed to Kati.


Once players have collected the policies Dr. Graham will tell them they can produce a helper to aid in the breaking of their curse. Do not tell them what their aid will look like. They must purely pick it based on the name alone. They can choose between:

Voyant - a grey owl bear with a red belly who is friendly to the party.
DARIAH- a Flesh Golum who immediately becomes hostile to the party
MALLET- An ordinary bin appears. On a successful luck check it does not immediately attack the party. If you want it to be an enemy, have it roll a stealth check and hide until the final riddle.

---
	Side Note: In digital work, one must think about the tool they are using. Some tools are relatively easy to use with an intuitive interface like Voyant Tools and work across Windows, Mac and Linux. Therefore it is an owl bear, a creature which can be tamed. DARIAH as a topic modelling tool only works on Windows and even then took a while to download, and often has error messages when you on a topic. This means it can be hostile. It also encourages the user to have a list of stop words, or common words that they need to get rid of, making it more difficult to find the words you are most interested in. Therefore it is being represented by a flesh golum (think Frankenstein's monster) as setting it up and using it can feel like a jumbled mess. Mallet is represented by a mimic, as it is relatively easy to use, can blend in by being used across systems, and the use of the  "bin" command encourages one to imagine a bin.

---

Have players roll a luck check to see if the "aid" is friendly or not. You can fudge the DC on this to allow for the summoned aid to act as it should. However there are a couple of twists
1. On a nat 1 Voyant is hostile- there was a glitch
2. On a nat 20 DARIAH is friendly
3. Mallet's is a DC 14. 

## Encounter 2: Players choose how they will split the documents up. By choosing how they are going to split up the documents the following monsters can be created for them to fight.

"Now it is time to put the texts into the vat of algorithmia" says Dr. Graham "There are a few different ways you can do this, so choose wisely."

Get your players to organize the objects they have with them. Ask them the following probing questions.

Would you like to use all of the objects or only some?
If these were separated by the numbers you wrote down, what would that look like?
Where in the house did you find these items?
Which of these items are the smallest or largest?
Another creative way?

Ask the group of the ways they have now sorted the objects which they would like to choose to put into the vat. This will generate the monster they fight.

Fight the models
- All of the policies: Chimera 
- Age/Number: Hag
- Where in the house: Ettin, greater
- Size: Black Pudding

Upon the final hit the enemy will explode and bits of it will fly into various buckets. These are the topics which the model has generated. These buckets must now destroyed except for one in order to break the curse. This is a way of demonstrating the buckets topics are sorted into.

## Finale:  Destroy Nine of the Ten Buckets

This is where we make meaning out of what we have. 

In front of you you find ten buckets filled with words. 
"OH!" says Dr. Graham. "I was told when I was posing for this painting that an important note would be left on the bar! This must be what the painter was talking about!"

Players will then go over to the bar and be given a riddle and a sheet which explains the buckets and the words in them.

---
Each bucket is based off of topic modelling results from Mallet and Voyant. While the both produced twenty and five terms respectively, my buckets will have seven words as that is much more manageable.

---

### Riddle 

Many buckets but one must remain. 
Follow the clues so no more creatures are slain.
Only then will you and Dr. Graham be released from this great pain.


"Nativity is important for we all start out somewhere, and who are work is for is at the centre. A declaration is not what you need. So begone and find a cultural steed. Remember to give back what was not yours to take, and object to items for goodness sake. When all is said and done we think about what is left. Our duties to care for our collection, act as stewards, and provide education. For what you have all brought together could be thought of by a nation, as a collection of artifacts with purpose and reason. With all topic models we must look at the forest and the trees. As long as we think critically, maybe with ease, we shall build museums fit for our communities."

See: [Buckets](BucketsforTTRPG.pdf)

Answer: indigenous, cultural, repatriation, community, remains, care, collection

## Ending
When the last bucket is placed on the shelf a sudden blast of air ripples through the room. You are overtaken by a sudden bright light. The light is so strong you swear it is the colour of Graham crackers. Then darkness.

As you open your eyes, you find yourselves in the tavern back in your booth. The tavern is warmly lit with candles and a hearth which crackles merrily. A dozen booths line the edges under frosted windows. Another dozen or so tables are scattered through out with two plush two rocking chairs by the fire. Above the hearth is a painting. 

Please make a Perception check: DC 10.

Failure:
- This is the same tavern you have been in all night

Success
- Everything appears to be the same as it was before. There are no buckets, the door to the basement is firmly shut and any signs of disturbance are naught.
- However, one thing catches your eye. The painting above the fireplace has been replaced. Instead of Dr. Graham it is your adventuring party, all smiling together in front of the Model's Topic.
- Below the inscription reads: "The Digital Humanists/party name, forever friends of the Model's Topic."

Suddenly you hear something hit your table. The bartender has brought over a large package for the party. As you open the package you find an assortment of objects.
- (Roll 1d6 to determine which of the four digit numbers they wrote down) ball bearings 
- A book titled "(pick one of the books) in your pants"
- four potions of greater healing
- (an object that starts with the first letter of your first name)
- 500 gold pieces
"Oh, and remember," the bartender says. "You folks eat, drink, and sleep here for free for life you hear."

The next day you see a familiar human man walking down the street with a pack of students from the nearby university. He has glasses, a grey flat cap, and a sense of play and support around him. As he walks by the tavern he says: "Now, as you can see, Topic Modelling is dependent on the corpus you put into the model. It's size, how you have decided to sort it. The number of topics you decide to have. The number of terms. It all matters. As you go through my class remember that you cannot do this alone. In isolation we can become stuck. But it is through challenging our own thinking, working together, and failing gloriously that we create the best work."

The End

## Monsters

### Flesh Golem/DARIAH
[![Flesh Golem](https://www.dndbeyond.com/avatars/thumbnails/30783/970/1000/1000/638062024851930870.png)](https://www.dndbeyond.com/avatars/thumbnails/30783/970/1000/1000/638062024851930870.png)

[Flesh Golem](https://www.dndbeyond.com/monsters/16863-flesh-golem)

Medium Construct, Neutral

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 9

Hit Points 93 (11d8 + 44)

Speed 30 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

19 (+4)

DEX

9 (-1)

CON

18 (+4)

INT

6 (-2)

WIS

10 (+0)

CHA

5 (-3)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Damage Immunities Lightning, Poison; Bludgeoning, Piercing, and Slashing from Nonmagical Attacks that aren't Adamantine

Condition Immunities [Charmed](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#CharmedCondition), [Exhaustion](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#ExhaustionCondition), [Frightened](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#FrightenedCondition), [Paralyzed](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#ParalyzedCondition), [Petrified](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#PetrifiedCondition), [Poisoned](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#PoisonedCondition)

Senses [Darkvision](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Darkvision) 60 ft., Passive Perception 10

Languages Understands the languages of its creator but can't speak

Challenge 5 (1,800 XP)

Proficiency Bonus +3

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Traits

_**Berserk.**_ Whenever the golem starts its turn with 40 hit points or fewer, roll a d6. On a 6, the golem goes berserk. On each of its turns while berserk, the golem attacks the nearest creature it can see. If no creature is near enough to move to and attack, the golem attacks an object, with preference for an object smaller than itself. Once the golem goes berserk, it continues to do so until it is destroyed or regains all its hit points.

The golem's creator, if within 60 feet of the berserk golem, can try to calm it by speaking firmly and persuasively. The golem must be able to hear its creator, who must take an action to make a DC 15 Charisma ([Persuasion](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills)) check. If the check succeeds, the golem ceases being berserk. If it takes damage while still at 40 hit points or fewer, the golem might go berserk again.

_**Aversion of Fire.**_ If the golem takes fire damage, it has disadvantage on attack rolls and ability checks until the end of its next turn.

_**Immutable Form.**_ The golem is immune to any spell or effect that would alter its form.

_**Lightning Absorption.**_ Whenever the golem is subjected to lightning damage, it takes no damage and instead regains a number of hit points equal to the lightning damage dealt.

_**Magic Resistance.**_ The golem has advantage on saving throws against spells and other magical effects.

_**Magic Weapons.**_ The golem's weapon attacks are magical.

Actions

_**Multiattack.**_ The golem makes two slam attacks.

_**Slam.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 13 (2d8 + 4) bludgeoning damage.
### Owlbear/Voyant
Large Monstrosity, Unaligned

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 13 (natural armor)

Hit Points 59 (7d10 + 21)

Speed 40 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

20 (+5)

DEX

12 (+1)

CON

17 (+3)

INT

3 (-4)

WIS

12 (+1)

CHA

7 (-2)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Skills [Perception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +3

Senses [Darkvision](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Darkvision) 60 ft., Passive Perception 13

Languages --

Challenge 3 (700 XP)

Proficiency Bonus +2

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Traits

_**Keen Sight and Smell.**_ The owlbear has advantage on Wisdom ([Perception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills)) checks that rely on sight or smell.

Actions

_**Multiattack.**_ The owlbear makes two attacks: one with its beak and one with its claws.

_**Beak.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one creature. _Hit:_ 10 (1d10 + 5) piercing damage.

_**Claws.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 14 (2d8 + 5) slashing damage.

(Basic Rules (2014) page 147)
[Owlbear - Monsters - D&D Beyond](https://www.dndbeyond.com/monsters/16975-owlbear)
### Mimic/Mallet

[![Mimic|345](https://www.dndbeyond.com/avatars/thumbnails/30833/408/1000/1000/638063863232165584.png)](https://www.dndbeyond.com/avatars/thumbnails/30833/408/1000/1000/638063863232165584.png)

[Mimic](https://www.dndbeyond.com/monsters/16957-mimic)

Medium Monstrosity (Shapechanger), Neutral

![283](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 12 (natural armor)

Hit Points 58 (9d8 + 18)

Speed 15 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

17 (+3)

DEX

12 (+1)

CON

15 (+2)

INT

5 (-3)

WIS

13 (+1)

CHA

8 (-1)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Skills [Stealth](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +5

Damage Immunities Acid

Condition Immunities [Prone](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#ProneCondition)

Senses [Darkvision](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Darkvision) 60 ft., Passive Perception 11

Languages --

Challenge 2 (450 XP)

Proficiency Bonus +2

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Traits

_**Shapechanger.**_ The mimic can use its action to polymorph into an object or back into its true, amorphous form. Its statistics are the same in each form. Any equipment it is wearing or carrying isn't transformed. It reverts to its true form if it dies.

_**Adhesive (Object Form Only).**_ The mimic adheres to anything that touches it. A Huge or smaller creature adhered to the mimic is also [grappled](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#GrappledCondition) by it (escape DC 13). Ability checks made to escape this grapple have disadvantage.

_**False Appearance (Object Form Only).**_ While the mimic remains motionless, it is indistinguishable from an ordinary object.

_**Grappler.**_ The mimic has advantage on attack rolls against any creature [grappled](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#GrappledCondition) by it.

Actions

_**Pseudopod.** Melee Weapon Attack:_ +5 to hit, reach 5 ft., one target. _Hit:_ 7 (1d8 + 3) bludgeoning damage. If the mimic is in object form, the target is subjected to its Adhesive trait.

_**Bite.** Melee Weapon Attack:_ +5 to hit, reach 5 ft., one target. _Hit:_ 7 (1d8 + 3) piercing damage plus 4 (1d8) acid damage.

(Basic Rules (2014) pg 332) ([Mimic - Monsters - D&D Beyond](https://www.dndbeyond.com/monsters/16957-mimic))


### Chimera (All the things)
[Chimera](https://www.dndbeyond.com/monsters/16823-chimera)

Large Monstrosity, Chaotic Evil

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 14 (natural armor)

Hit Points 114 (12d10 + 48)

Speed 30 ft., Fly 60 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

19 (+4)

DEX

11 (+0)

CON

19 (+4)

INT

3 (-4)

WIS

14 (+2)

CHA

10 (+0)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Skills [Perception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +8

Senses [Darkvision](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Darkvision) 60 ft., Passive Perception 18

Languages Understands Draconic but can’t speak

Challenge 6 (2,300 XP)

Proficiency Bonus +3

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Actions

_**Multiattack.**_ The chimera makes three attacks: one with its bite, one with its horns, and one with its claws. When its fire breath is available, it can use the breath in place of its bite or horns.

_**Bite.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 11 (2d6 + 4) piercing damage.

_**Horns.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 10 (1d12 + 4) bludgeoning damage.

_**Claws.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 11 (2d6 + 4) slashing damage.

_**Fire Breath (Recharge 5–6).**_ The dragon head exhales fire in a 15-foot cone. Each creature in that area must make a DC 15 Dexterity saving throw, taking 31 (7d8) fire damage on a failed save, or half as much damage on a successful one.
[Chimera - Monsters - D&D Beyond](https://www.dndbeyond.com/monsters/16823-chimera)
Basic Rules (2014) pg 121
### Night Hag (Age/Number)
[![Night Hag](https://www.dndbeyond.com/avatars/thumbnails/30788/622/1000/1000/638062177695355747.png)](https://www.dndbeyond.com/avatars/thumbnails/30788/622/1000/1000/638062177695355747.png)

[Night Hag](https://www.dndbeyond.com/monsters/16965-night-hag)

Medium Fiend, Neutral Evil

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 17 (natural armor)

Hit Points 112 (15d8 + 45)

Speed 30 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

18 (+4)

DEX

15 (+2)

CON

16 (+3)

INT

16 (+3)

WIS

14 (+2)

CHA

16 (+3)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Skills [Deception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +7, [Insight](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +6, [Perception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +6, [Stealth](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +6

Damage Resistances Cold, Fire; Bludgeoning, Piercing, and Slashing from Nonmagical Attacks that aren't Silvered

Condition Immunities [Charmed](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#CharmedCondition)

Senses [Darkvision](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Darkvision) 120 ft., Passive Perception 16

Languages Abyssal, Common, Infernal, Primordial

Challenge 5 (1,800 XP)

Proficiency Bonus +3

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Traits

_**Innate Spellcasting.**_ The hag's innate spellcasting ability is Charisma (spell save DC 14, +6 to hit with spell attacks). She can innately cast the following spells, requiring no material components:

At will: [detect magic](https://www.dndbeyond.com/spells/2065-detect-magic), [magic missile](https://www.dndbeyond.com/spells/2176-magic-missile)

2/day each: [plane shift](https://www.dndbeyond.com/spells/2206-plane-shift) (self only), [ray of enfeeblement](https://www.dndbeyond.com/spells/2225-ray-of-enfeeblement), [sleep](https://www.dndbeyond.com/spells/2254-sleep)

_**Magic Resistance.**_ The hag has advantage on saving throws against spells and other magical effects.

Actions

_**Claws.**_(Hag Form Only). _Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 13 (2d8 + 4) slashing damage.

_**Change Shape.**_ The hag magically polymorphs into a Small or Medium female humanoid, or back into her true form. Her statistics are the same in each form. Any equipment she is wearing or carrying isn't transformed. She reverts to her true form if she dies.

_**Etherealness.**_ The hag magically enters the Ethereal Plane from the Material Plane, or vice versa. To do so, the hag must have a heartstone in her possession.

_**Nightmare Haunting (1/Day).**_ While on the Ethereal Plane, the hag magically touches a sleeping humanoid on the Material Plane. A [protection from evil and good](https://www.dndbeyond.com/spells/2221-protection-from-evil-and-good) spell cast on the target prevents this contact, as does a [magic circle](https://www.dndbeyond.com/spells/2174-magic-circle). As long as the contact persists, the target has dreadful visions. If these visions last for at least 1 hour, the target gains no benefit from its rest, and its hit point maximum is reduced by 5 (1d10). If this effect reduces the target's hit point maximum to 0, the target dies, and if the target was evil, its soul is trapped in the hag's soul bag. The reduction to the target's hit point maximum lasts until removed by the [greater restoration](https://www.dndbeyond.com/spells/2129-greater-restoration) spell or similar magic.

Basic Rules (2014) pg 319
[Night Hag - Monsters - D&D Beyond](https://www.dndbeyond.com/monsters/16965-night-hag)

### Ettin, Greater (Where in the House)

[![Ettin](https://www.dndbeyond.com/avatars/thumbnails/30783/726/1000/1000/638062016402079484.png)](https://www.dndbeyond.com/avatars/thumbnails/30783/726/1000/1000/638062016402079484.png)

[Ettin](https://www.dndbeyond.com/monsters/16860-ettin)

Large Giant, Chaotic Evil

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 12 (natural armor)

Hit Points 85 (10d10 + 30)

Speed 40 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

21 (+5)

DEX

8 (-1)

CON

17 (+3)

INT

6 (-2)

WIS

10 (+0)

CHA

8 (-1)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Skills [Perception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills) +4

Senses [Darkvision](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Darkvision) 60 ft., Passive Perception 14

Languages Giant, Orc

Challenge 4 (1,100 XP)

Proficiency Bonus +2

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Traits

_**Two Heads.**_ The ettin has advantage on Wisdom ([Perception](https://www.dndbeyond.com/sources/dnd/free-rules/playing-the-game#Skills)) checks and on saving throws against being [blinded](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#BlindedCondition), [charmed](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#CharmedCondition), [deafened](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#DeafenedCondition), [frightened](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#FrightenedCondition), [stunned](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#StunnedCondition), and knocked [unconscious](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#UnconsciousCondition).

_**Wakeful.**_ When one of the ettin’s heads is asleep, its other head is awake.

Actions

_**Multiattack.**_ The ettin makes two attacks: one with its battleaxe and one with its morningstar.

_**Battleaxe.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 14 (2d8 + 5) slashing damage.

_**Morningstar.** Melee Weapon Attack:_ +7 to hit, reach 5 ft., one target. _Hit:_ 14 (2d8 + 5) piercing damage.

Basic Rules (2014) pg 308
### Black Pudding (Size)
[![Black Pudding](https://www.dndbeyond.com/avatars/thumbnails/30834/144/1000/1000/638063882400735307.png)](https://www.dndbeyond.com/avatars/thumbnails/30834/144/1000/1000/638063882400735307.png)

[Black Pudding](https://www.dndbeyond.com/monsters/16808-black-pudding)

Large Ooze, Unaligned

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Armor Class 7

Hit Points 85 (10d10 + 30)

Speed 20 ft., Climb 20 ft.

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

STR

16 (+3)

DEX

5 (-3)

CON

16 (+3)

INT

1 (-5)

WIS

6 (-2)

CHA

1 (-5)

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Damage Immunities Acid, Cold, Lightning, Slashing

Condition Immunities [Blinded](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#BlindedCondition), [Charmed](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#CharmedCondition), [Deafened](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#DeafenedCondition), [Exhaustion](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#ExhaustionCondition), [Frightened](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#FrightenedCondition), [Prone](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#ProneCondition)

Senses [Blindsight](https://www.dndbeyond.com/sources/dnd/free-rules/rules-glossary#Blindsight) 60 ft. (blind beyond this radius), Passive Perception 8

Languages --

Challenge 4 (1,100 XP)

Proficiency Bonus +2

![](https://www.dndbeyond.com/file-attachments/0/579/stat-block-header-bar.svg)

Traits

_**Amorphous.**_ The pudding can move through a space as narrow as 1 inch wide without squeezing.

_**Corrosive Form.**_ A creature that touches the pudding or hits it with a melee attack while within 5 feet of it takes 4 (1d8) acid damage. Any nonmagical weapon made of metal or wood that hits the pudding corrodes. After dealing damage, the weapon takes a permanent and cumulative −1 penalty to damage rolls. If its penalty drops to −5, the weapon is destroyed.

Nonmagical ammunition made of metal or wood that hits the pudding is destroyed after dealing damage.

The pudding can eat through 2-inch-thick, nonmagical wood or metal in 1 round.

_**Spider Climb.**_ The pudding can climb difficult surfaces, including upside down on ceilings, without needing to make an ability check.

Actions

_**Pseudopod.** Melee Weapon Attack:_ +5 to hit, reach 5 ft., one target. _Hit:_ 6 (1d6 + 3) bludgeoning damage plus 18 (4d8) acid damage. In addition, nonmagical armor worn by the target is partly dissolved and takes a permanent and cumulative −1 penalty to the AC it offers. The armor is destroyed if the penalty reduces its AC to 10.

Reactions

_**Split.**_ When a pudding that is Medium or larger is subjected to lightning or slashing damage, it splits into two new puddings if it has at least 10 hit points. Each new pudding has hit points equal to half the original pudding's, rounded down. New puddings are one size smaller than the original pudding

Basic Rules (2014) pg. 337 [Black Pudding - Monsters - D&D Beyond](https://www.dndbeyond.com/monsters/16808-black-pudding)
## Why a TTRPG One Shot

The reasons I chose to do a Dungeons and Dragons are quite simple. Firstly, when else am I going to be allowed to be creative for an assignment? Secondly, as I went along with doing the experiment, the concept made more and more sense to me. This is not your typical game. It is meant to make you think about the decisions you make and the sources you collect. In essence, you need to think about the corpus. 

Having a scavenger hunt to collect resources is a way to mimic finding scholarly sources. You try to use keywords or prompt and then you start collecting. It might be chaotic at first, and you might not find exactly what you are looking for, but you will find ways to make it all work in the end. You might reach out to others to get ideas, and collaborate to create a corpus which you can use. Which is again the essence of collaborative story-based game play.

While the point of digital humanities is to engage in the digital sphere, I wanted to challenge that by creating a game which takes a digital tool and play with it in the non-digital world. I wanted to create something that I would play with my friends and would ask one to reflect on the decisions they make. This is exemplified by Klaus P Jantke and Tim Hume who state: “[w]hen humans play, there occur emotional a cognitive processes of meaning construction.” (Janke and Hume, 2015, 654) Those  who play my TTRPG will construct meaning out of what is being asked of them and therefore be able to understand the implications of their decision-making. For example, by choosing how to sort their collected items they will spawn a different creature to fight. Other scholars have written about the use of Tabletop Role-playing Games and their use in education including Michael Shoenberger (2022) and Dimitra Petousi et al.(2025) It also relates to Bethany Nowviskie's blog titled "resistance in the materials" (2013) which highlights the "learning curve" associated with digital humanities. This is my form of resistance.

 Also if digital work is best done in collaboration, then collaborative storytelling is a way of fostering the collaboration. In their dissertation _Dungeons and Dragons as Game Based Learning_ Moses Allen states: "Storytelling is in our nature and our stories have always been educational. Good storytelling demonstrates the pinnacle of human communication skills." (Allen, 2026, 11) Storytelling also invites play which was a theme in our October first lecture.
 
Overall I created this in order to bring the digital into the physical world (phygital), emphasise the importance of storytelling, and make something I would enjoy playing with my friends.

### Character Generation

I used FastCharacter a character generating website which pulls from the players handbook. I used this resource because generating characters can be difficult and I wanted to make a character for each of the nine classes. There were many aspects I could control in the character generation process such as choosing “standard array” for the ability scores, which class and subclass I would give the characters, their feats, and their background. For most of the characters I chose the “scribe” background as those characters are often associated with education. It also made sense as most of the characters were museum employees, which means they are likely highly educated. For one character I chose the noble background to represent museum donors and board members. I wrote the backstories individually and used some of the traits, bonds, ideals, and flaws suggested by the character generator to inform the character’s story. Such as Elelyel, a curator is introverted and driven, two traits which I have seen in the curators I know. I have copies of most of the character’s original generated character sheets; however, I missed a couple. Please contact me if you would like copies of them.

### Use of AI

When building my character sheets I wanted to make the built-in spellcasting section. In the spell casting section, I wanted to have spell names and reference links. To do this I asked co-pilot on Github how to turn the spells and links I had provided into html code. What it gave me was a breakdown of the code with headers, links and names. The AI noted that the file I am using in the layout folder uses Jekell which uses YAML and can render html. I then asked how to make it to the previously established section could be filled in on individual markdown files. I previously figured out how to make small changes such as adding “speed”, “to_hit” and separate proficient and expertise skills sections to the tables in the character layout by copying and making name changes to Dr. Graham’s code. However, when it came to making a whole new spell section with links, I became overwhelmed and asked the AI to write the code. As I pasted in the code, I recognized the same markers on the AI’s code and Dr. Grahams. For example, the use of the percentage sign and the use of “if” and “end” which I believe are used in making loops. I then added a table for the players spell ability, save, and attack.

While I was not happy to use AI, I knew that given my limited coding knowledge I was not going to be able write the code in a timely manner that would not result in a breakdown. Therefore, to save myself the time and emotional anguish I elected to use the resources at my disposal.

A link to my conversation can be found here: [Copilot Link](tue_dec_08_2026_rendering_spells_in_jekyll_markdown_files.md) 

### Bibliography

Allen, Moses. *Dungeons and Dragons as Game-Based Learning*. PhD. Dissertation, University of New Mexico. May 2026. [Dungeons and Dragons as Game-Based Learning - ProQuest](https://www.proquest.com/docview/3353147843?pq-origsite=primo)
 
D&D Beyond [D&D Beyond website](https://www.dndbeyond.com/en)

Fast Character [fastcharacter.com](https://fastcharacter.com/)

Jantke, K. P. and T. Hume. "Effective learning through meaning construction in digital role playing games." *2015 IEEE International Conference on Consumer Electronics (ICCE)*, Las Vegas, NV, USA, 2015, pp. 653-656, doi: 10.1109/ICCE.2015.7066566.  [Effective learning through meaning construction in digital role playing games | IEEE Conference Publication | IEEE Xplore](https://ieeexplore-ieee-org.proxy.library.carleton.ca/document/7066566)

Nowviskie, Bethany. "Resistance in the Materials" Blog, January 4, 2013. [resistance in the materials – Bethany Nowviskie](https://nowviskie.org/2013/resistance-in-the-materials/)

Petousi, Dimitra, et. al. "The Intersection of Play and History: Integrating Historical Content in Tabletop Role-Playing Games for Education." *FDG '25: Proceedings of the 20th International Conference on the Foundations of Digital Games* no. 44, (2025): 1-11. [The Intersection of Play and History: Integrating Historical Content in Tabletop Role-Playing Games for Education | Proceedings of the 20th International Conference on the Foundations of Digital Games](https://dl.acm.org/doi/10.1145/3723498.3723811) 

Tracy, Daniel G and Elizabeth Massa Hoiem. "Scaffolding and Play Approaches to Digital Humanities Pedagogy: Assessment and Iteration in Topically-Driven Courses." *Digital Humanities Quarterly* 11, no. 4 (2017). [Scaffolding and Play Approaches to Digital Humanities Pedagogy: Assessment and Iteration in Topically-Driven Courses - ProQuest](https://www.proquest.com/openview/99c95e5723838a2193cff12df99b8ad2/1?pq-origsite=gscholar&cbl=5124193)

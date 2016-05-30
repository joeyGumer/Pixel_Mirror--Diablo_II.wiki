#Game Design Document#

##Game Pillars##

* **Accessibility:** improve interface usability based on recent studies of efficiency and effectiveness, addition to providing a more gradual character growth.
* **Powerful characters/Epicness:** we want the player feels he has great power and control from the beginning.
* **Blood:** blood is the basic pillar for all new character skills and visual aspect, highlighting front of the other champions.

##Real-Time Combat

Battle is conducted in real-time, using an isometric oblique top-down viewpoint. Players fight monsters to level their character up and gain better items.

**Melee Combat:**
* To attack a monster in the Play Area, move your cursor over the monster and left-click. If you have a melee attack set as your Left Action Icon, your character will move toward the monster and attack it.

**Ranged Combat:**
* When using a ranged weapon, you to stand, fight, or cast spells while remaining in place.

**Using Skills and Spells:**
* Your character employs a variety of skills and spells that you activate by using the left and right mouse buttons. You can change which skill or spell is associated with either mouse button by left-clicking on the Left or Right Action Icons.
* Left-clicking on these icons brings up a menu of all the possible skills and spells for that mouse button. While all active skills are available on the right mouse button, only direct attack skills are available on the left. As your character learns new skills, they appear in these menus.

##Item Management##

To pick up items or interact with objects in the world, highlight the item or object with the cursor and left-click. In this way you can pick up items on the ground.

When you pick up an item, the item goes into your character’s Inventory. You can open your Inventory at any time. The Inventory screen takes up half of the Play Area. Notice that the game continues in the other half without pausing.

Backpack - The large area near the bottom of the screen is your character’s backpack. Items of different sizes take up varying amounts of room in your backpack. Careful packing and rearrangement can maximize the amount you can carry, but from time to time you must decide what to carry or even what to simply throw on the ground.

To equip wearable items, simply pick up the item from your inventory and drop it onto the appropriate location on your character. Only the equipped objects will change the attributes.

Items will be distributed by their rarity:
* **Common items:** low attributes.
* **Rare Items:** regular attributes.
* **Legendary Items:** high attributes.

####Item type:

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Gems.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Amulets.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Rings.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Runes.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Armor.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Consumables.png)

####The equipment areas on your character include:
* **1 Armor:** This is where you equip any Armor set.
* **3 Jewelry:** This is where you equip any Jewelry.
* **3 Runes:** This is where you equip any Rune.
* **3 Gems:** This is where you equip any Gem.

##Skill Management

There are three Skill trees and your character will be able to specialize in different skills, which will determine how you should distribute Pure Blood points. It will not be possible to specialize in every skill, so each character will be forced to spend their points on especific skills.

Your character doesn't level up, you just can upgrade your skills using Pure Blood and increasing its power.

##Quests and narrative structure##

###Diablo II: Blood Harvest

The storyline of Diablo II Blood Harvest is played through permanent death and randomization. Permanent death meaning that once the player dies, nothing comes back. It’s like the game restarts completely. Randomization means that any time a player turns on the game, it’s a completely new experience with each level being different than the last play through.

##Controls##

* **A (or C):** Toggles Character Attributes screen on/off.
* **B (or I):** Toggles Backpack/Inventory screen on/off.
* **O:** Toggles Hirable Inventory screen on/off.
* **W:** Toggles between primary and secondary weapon/shield configurations.
* **P:** Toggles the Party screen on/off.
* **M:** Toggles the Message log on/off.
* **Q:** Toggles the Quest log on/off.
* **H:** Brings up the Help overlay.
* **T:** Toggles Skill Tree screen on/off.
* **S:** Toggles mouse button Skill menu overlay on/off.
* **F1 through F8:** Readies (or sets) the associated Left or Right Mouse Button Skill.
* **unassigned:** Eight more skill hotkeys that operate like F1 – F8.
* **Mouse wheel up:** Scrolls up through all hotkeyed (F1-F8) skills in the Right Mouse Button slot.
* **Mouse wheel down:** Scrolls down through all hotkeyed (F1-F8) skills in the Right Mouse Button slot.
* **~:** Toggles a belt larger than 1x4 open/closed.
* **1, 2, 3, and 4:** Uses the item in that belt slot.
* **Enter:** Opens/closes In-Game Chat overlay.
* **Ctrl:** Hold down to run.
* **R:** Toggles auto-run mode on /off.
* **Shift:** Hold down while clicking the left or right mouse button to use that skill while standing in place.
* **Alt:** Highlights all items dropped on the ground.
* **Z:** Toggle all party member portraits on/off.
* **Tab:** Toggles the Automap on/off.
* **V:** Toggles the MiniMap location between upper-left and right corners.
* **Home:** Centers the fullscreen Automap (if NumLock is off). F9 – Centers the Automap on the player.
* **F10:** Toggles Automap fading on/off.
* **F11:** Toggles party member display on/off in Automap.
* **F12:** Toggles player/NPC name display on/off in the Automap.
* **Numeric Keypad:** Voice communication (turn NumLock on for the following)
* **0:** Player character says, "Help!"
* **1:** Player character says, "Follow me."
* **2:** Player character says, "For you."
* **3:** Player character says, "Thanks."
* **4:** Player character says, "Sorry!"
* **5:** Player character says, "Bye."
* **6:** Player character says, "Die Move."
* **7:** Player character says, "Retreat!"
* **Print Screen:** Saves the screen to your Diablo II directory as "screenshotX.jpg."
* **Spacebar:** Cancels all the above screens and overlays to return to gameplay.
* **N:** Clears all text messages from the screen.

##Vampire##

###Stats###
The vampire has stats that are affected by the items that the player obtains and equips. Every bit of information can be found in-game pressing C by default, which opens the stats panel:

* **Class name:** this shows the name of the class that is being used, in this case, the Vampire class.
* **Pure blood:** this panel shows the amount of pure blood that the player has. This is the currency used to buy skills  and upgrade them. To do so, it is necessary to press the key S set by default.
* **Life:** it shows the current and the total life of the character.
* **Basic attack:** it shows the total basic attack damage of the character.
* **Vitality:** the vitality increases the maximum life and the life regeneration of the character.
* **Strength:** the strength increases the basic attack damage and the maximum stamina of the character.
* **Dexterity:** the dexterity increases the bonus martial damage and the maximum stamina of the character. The bonus martial damage improves the skills from the Martial Blood branch.
* **Intelligence:** the intelligence increases the bonus spell damage and the maximum blood charges of the character. The bonus spell damage improves the skills from the Blood Spells branch.
* **Stamina:** it shows the current and the total stamina of the character.
* **Luck:** the luck increases the quality and quantity of the items dropped by the enemy creatures.
* **Resistance:** the resistance represents the total armor of the character.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Attributes.png)

###Skill tree###

We create three skill trees each with five skills. One based on melee attacks, another on spells and the last on summoning.

###Martial Blood###

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_1.2.1.png)**· Stinging strike:**

* **Required Pure Blood:** 1.500
* **Prerequisites:** None
* **Charge-up Skill:** through extensive training in blood vessels, Vampires have developed the ability to perceive pathways where more blood flows in their foes and target these locations. Powerful strike.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Stinging%20Strike.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_1.2.2.png)**· Bat Strike:**

* **Required Pure Blood:** 2.500
* **Prerequisites:** Stinging Strike
* **Charge-Up Skill:** a properly trained Vampire can focus her mind to draw upon the ambient energies surrounding her. Using this skill she can drain her adversary life. Powerful strike that heals.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Bat%20Strike.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_1.1.1.png)**· Wild Talon (kick):**

* **Required Pure Blood:** 1.500
* **Prerequisites:** None
* **Finishing Move:** an assassin Vampire is taught to utilize her entire body as a weapon using this skill. Powerful kick.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Wild%20Talon.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_1.1.2.png)**· Soul of Ice (kick):**

* **Required Pure Blood:** 2.500
* **Prerequisites:** Red Talon
* **Finishing Move:** the Vampire absorbs the essence for every strike that’s why she is able to chill opponents because of blood loss. Kick that slows the enemies.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Soul%20of%20Ice.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_1.3.1.png)**· Krobus Arts:**

* **Required Pure Blood:** 2.000
* **Prerequisites:** None
* **Improvement:** this mighty skill allows the Vampire trained in its arts to prepare an attack that gives off powerful ancestral energies. The next basic attacks are more powerful.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Krobus.png)

###Blood Spells

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_2.1.1.png)**· Blood Arrow:**

* **Required Pure Blood:** 1.500
* **Prerequisites:** None
* **Charge-up Skill:** gathering a small amount of blood, the Vampire hurls darts of blood at those who would seek to injure her. Throws a blood projectile at the chosen direction.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Blood%20Arrow.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_2.1.2.png)**· Bloodbomb:**

* **Required Pure Blood:** 2.500
* **Prerequisites:** Blood Arrow
* **Charge-up Skill:** the Vampire can collect a large amount of blood and contain it within a globe of energy, those energies are released in a devastating explosion upon impact. Throws a big blood projectile at the chosen direction.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Bloodbomb.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_2.2.1.png)**· Vampire breath:**

* **Required Pure Blood:** 1.500
* **Prerequisites:** None
* **Finishing Move:** using this spell, a Vampire can reach into the depths of her being and issue forth a gout of blood, damaging any opponents standing within its reach. Damage the enemies found within its area.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Vampire%20breath.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_2.2.2.png)**· Red Feast:**

* **Required Pure Blood:** 2.500
* **Prerequisites:** Vampire breath or Blood Arrow
* **Finishing Move:** the Vampire is able to suck the blood of more than one enemy to recover large amount of life, standing still during the course.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Red%20Fest.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_3.1.1.png)**· Herd of bats:**

* **Required Pure Blood:** 2.000
* **Prerequisites:** None
* **Improvement:** invokes a herd of bats in an area, which attack the enemies inside. Deal damage over time.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Herd%20of%20Bats.png)

###Night passives

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_3.1.2.png)**. Lust:**

* **Required Pure Blood:** 1.500
* **Prerequisites:** None
* **Passive:** your Basic Attack generates an additional Blood Charge, increasing the maximum Life at the same time.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Lust.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_2.3.1.png)**. Undead:**

* **Required Pure Blood:** 2.500
* **Prerequisites:** Lust
* **Passive:** when you receive fatal damage, you instead become immune to damage, gain “x”% increased damage and gain “x” Life per Kill for 4 seconds. This effect may occur once every 60 seconds.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Undead.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_3.2.1.png)**. Shadows walker:**

* **Required Pure Blood:** 1.500
* **Prerequisites:** None
* **Improvement:** becoming momentarily invisible and untargetable. When time reach zero or the player attacks an enemy, the skill will stop.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Shadows%20Walker.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_3.2.2.png)**· Clotted blood Skin:**

* **Required Pure Blood:** 2.000
* **Prerequisites:** Shadows Walker
* **Improvement:** the Vampire can form a protective skin of coagulated blood to reduce received damage. This spell will spend Blood Charge per second, when charges reach zero or have passed their time effect, the bonus will disappear.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Clotted%20blood.png)

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Skill_3.3.1.png)**. Night ward:**

* **Required Pure Blood:** 2.000
* **Prerequisites:** None
* **Passive:** as long as you have not taken damage in the last 5 seconds you gain a protective shield that absorbs the next “x”% of your Life in damage. This effect may occur once every 60 seconds.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Night%20Ward.png)

##Enemies##

####Regular Enemies

**. Wolf:** fast, agile and with a moderate damage.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Wolf.png)

**. Crawler:** slow but strong.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Crawler.png)

**. Council Member:** strong melee enemy with a range spell.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Council%20Member.png)

**. Death:** wolf Summoner with a range attack.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Death(Summoner).png)

**. Fallen Shaman:** ranged enemy.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Shaman.png)

####Boss Enemies

**. Crawler Nest:** a nest able to expel acid to attack and summon crawlers.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Nest.png)

**. Andariel:** fearsome Sorceress of the underworld noted for its powerful ranged attack.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Andariel.png)

**. Izual:** dragon warrior efficient in short distances.

![](https://github.com/joeyGumer/Pixel_Mirror--Diablo_II/blob/Wiki_Images/Diablo2/Wiki_Images/Game%20Design%20Document/Izual.png)
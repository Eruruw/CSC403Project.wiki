# Interface
![Screenshot (57)](https://github.com/Eruruw/CSC403Project/assets/80413912/b28ec530-68e3-4dec-9ef0-83facfd0a6dd)
<br/>
- Health Points (HP) <br/>
The green bar above the player character and enemy. Whenever this reaches zero, the respective entity loses.

- Mana Points (MP) <br/>
The blue bar above the player character. This is used as a resource for magic.

- Tech Points (TP) <br/>
The purple bar above the player character. This is used as a resource for skills, and charges during battle by doing certain actions.

# Player Actions
 - Attack <br/>
Attacks the enemy, which then retaliates if still alive.

- Flee <br/>
Leaves the battle. Has a chance to fail, leaving the player vulnerable to an enemy's attack.

- Magic <br/>
Opens up another selection of options, each using Mana to perform.

- Skills <br/>
Opens up another selection of options, each using Tech Points to perform.

## Magic
 - Cutter <br/>
Swiftly attacks the enemy, doing less damage without using a turn. Uses 5 MP.

 - Pyroclasm <br/>
Burn all MP in order to do a devastating attack. Uses 20 MP.

 - Pray <br/>
Consume MP to regenerate 20 HP. Uses 10 MP.

## Skills
 - Focus <br/>
Forfeit a turn to gain more TP. Restores 40 TP.

 - Strike <br/>
Concentrate and perform a focused strike, dealing much more damage than normal. Uses 60 TP.

 - Meditate <br/>
Reflect upon yourself for a moment, restoring inner balance to gain 10 MP. Uses 30 TP.

# Methods Used For Each Section
## Interface
- HP, MP, TP <br/>
New values were created in the battle character class, which are then instantiated upon creation of a level. These values include Health, Mana, and Tech Points. Enemies also have mana and tech, but do not use them. These values are accessed when performing moves.

- Action Buttons <br/>
These are buttons found in the windows form toolbox. Currently, 4 are set to visible at a time, and if the magic or skills button is clicked, every button is hidden and the corresponding buttons for magic or skills are then shown. Clicking the back button reverses this.

## Player Actions
- Basic Actions <br/>
Each of these begin visible on the screen upon coming into contact with an enemy. They are set to hidden if the magic or skills menu is being shown.

- Magic <br/>
These buttons perform different actions in the battle script when clicked. Most of these access the player's Mana value in order to check if the player can perform the action with their current resources. Otherwise, the button does not do anything, prompting the player to hit the back button instead.

- Skills <br/>
These buttons perform different actions in the battle script when clicked. Most of these access the player's Tech value in order to check if the player can perform the action with their current resources. Otherwise, the button does not do anything, prompting the player to hit the back button instead.


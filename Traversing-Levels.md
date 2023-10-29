# Enemy Death
When a level is loaded, each enemy is instantiated and then passed to the battle form when a battle is created. To affect the instantiated enemy from the battle window, a function called, hideEnemy, was created in the level 1 window. When an enemy loses all of it's health, the battle window calls the function, hideEnemy, with a parameter that specifies which enemy is dead and closes the battle window.

        public static void hideEnemy(Enemy deadenemy) 
        {
            if (deadenemy == bossKoolaid)
            {
                bossPic.Hide();
                bossKoolaid = null;
            }
            else if (deadenemy == enemyCheeto)
            {
                cheetoPic.Hide();
                enemyCheeto = null;
            }
            else if (deadenemy == enemyPoisonPacket)
            { 
                poisinPacketPic.Hide();
                enemyPoisonPacket = null;
            }

            //show door if all enemies are dead
            if (bossKoolaid == null && enemyCheeto == null && enemyPoisonPacket == null)
            {
                exitDoor.Show();
            }
        }

* ## Door
  Once all enemies have been defeated, a door appears that will transport the player to the intermission screen. The code above shows how the level 
  checks if all enemies are dead.

  ![Screenshot 2023-10-29 165037](https://github.com/Eruruw/CSC403Project/assets/75499405/93c3bacf-b3d2-41a1-8e21-8165ef0934f5)

***
# Intermission Window
In order to traverse between levels, an intermission window was created to give the option of continuing to the next level or returning to the main menu.

![Screenshot 2023-10-29 162858](https://github.com/Eruruw/CSC403Project/assets/75499405/1a1e3994-58b8-4cb1-8722-e5748d96cbcd)

***


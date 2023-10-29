# Enemy Death
When a level is loaded, each enemy is instantiated and then passed to the battle form when a battle is created. To affect the instantiated enemy from the battle window, a function called, hideEnemy, was created in the level 1 window.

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


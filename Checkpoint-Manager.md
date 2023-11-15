# Level Completion
In order to save and load level completion data, CheckpointManager.cs was created to house the methods used to save and load the data. Also, a file called, checkpoint.json, was inserted into the data folder to give the checkpoint manager a file to read and write from/to.
                                           
                        {                                                                                                                 checkpoint.json
                         "Level1": false,
                         "Level2": false
                         }

* ## Saving Level Completion
  The function SaveLevelCompletion takes in a parameter called, level, that represents which level have been completed and needs to be saved. Initially, 
  the checkpoint.json file is filled with a key and boolean for each level as shown above. The SaveLevelCompletion function loads the json file as a 
  dictionary and changes the boolean of the inputed level to true. Finally, it coverts the dictionary to json format and saves it to the checkpoint.json 
  file.

         public static void SaveLevelCompletion(string level)
         {
              Dictionary<string, bool> existingData = LoadLevelCompletion();
              existingData[level] = true;
      
              // Convert the dictionary to a string format (JSON)
              string jsonData = JsonConvert.SerializeObject(existingData, Formatting.Indented);
  
              File.WriteAllText(checkpointFileName, jsonData);
         }
  * ### How To Use
    `CheckpointManager.SaveLevelCompletion("Level1");`

* ## Loading Level Completion
  The function LoadLevelCompletion returns the contents of checkpoint.json as a dictionary. If the file cannot be found, it returns an empty dictionary.

        public static Dictionary<string, bool> LoadLevelCompletion()
        {
            if (File.Exists(checkpointFileName))
            {
                string jsonData = File.ReadAllText(checkpointFileName);

                //convert jsonData to Dictionary
                return Newtonsoft.Json.JsonConvert.DeserializeObject<Dictionary<string, bool>>(jsonData);
            }
            return new Dictionary<string, bool>(); // Default value if the file doesn't exist.
        }

  * ### How To Use
  1. The var, loadedCompletion, stores the dictionary returned by the function, LoadLevelCompletion. 
  2. Then, isLevel1Complete holds the boolean value associated with the key, "Level1", in the checkpoint.json file. False is returned if no key is found.

          var loadedCompletion = CheckpointManager.LoadLevelCompletion();
          bool isLevel1Complete = loadedCompletion.ContainsKey("Level1") ? loadedCompletion["Level1"] : false;
***

# Inventory
in (PlayerPrefsManager.cs)

const string MASTER_VOLUME_KEY = "master_volume";                
// in c# constans are also used as static variable.

const string DIFFICULTY_KEY = "difficulty";
const string LEVEL_KEY = "level_unlocked_";

public static void SetMasterVolume (float volume)
{
  if (volume > 0f && volume < 1f)
  {
    PlayerPrefs.SetFloat (MASTER_VOLUME_KEY, volume);
  }
  else 
  {
    Debug.LogError ("volume is out of range");
  }
}

public static float GetMasterVolume ()
{
  return PlayerPrefs.GetFloat (MASTER_VOLUME_KEY);
}

public static void Unlocklevel (int level)
{
  if (level <= Application.LevelCount - 1)
  {
    PlayerPrefs.SetInt (Level_key + level.toString(), 1);
  }
  else
  {
    Debug.LogError ("level not unloked");
  }
}

public static bool IsLevelUnlocked (int level)
{
  int levelValue = Playerprefs.GetInt (Level_Key + level.toString());
  bool isLevelUnlocked = (levelValue == 1);

  if (level <= Application.LevelCount - 1)
  {
    return isLevelUnlocked;
  }
  else 
  {
    Debug.LogError ("trying to query level not in build order");
    return false;
  }
}

public static void SetDifficulty (float difficulty)
{
  if (difficulty >= 0f && difficulty <= 1f)
  {
    PlayerPrefs.SetFloat (Difficulty_Key, difficulty);
  }
  else 
  {
    Debug.LogError ("Set your type");
  }
}

public static float GetDifficulty ()
{
  return PlayerPrefs.GetFloat (Difficulty_Key); 
}
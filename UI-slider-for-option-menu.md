in (ObjectController.cs)
Using UnityEngine.UI;

public Slider volumeSlider, difficultySlider;
puyblic LevelManager levelManager;

private MusicManager musicManager;

void Start ()
{
  musicManager = GameObject.FindObjectOfType<MusicManager> ();
  volumeSlider.value = PlayerPrefsManager.GetMasterVolume ();
  difficultySlider.value = PlayerPrefsManager.GetDifficulty ();
}

void Update ()
{
  musicManager.SetVolume (volumeSlider.value);
}

Public void SaveAndExit ()
{
  PlayerPrefsManager.SetMasterVolume (volumeSlider.value);
  PlayerPrefsManager.SetDifficulty (difficultySlider.value);
  levelManager.LoadLevel ("Start Screen");
}

public void SetDefaults ()
{
  volumeSlider.value = 0.08f;
  difficultySlider.value = 2f;
}

in (MusicManager.cs)

public void ChangeVolume (float volume)
{
  audioSource.volume = volume;
}


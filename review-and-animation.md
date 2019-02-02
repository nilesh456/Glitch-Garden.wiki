// in this we are going to make our music player to set have the exact value we have set on the volume option.
// for that we have created a empty gameobject (script) that will read the value of the volume option in the start screen.
in (SetStartVolume.cs)

 private MusicPlayer musicPlayer;

void Start () {
        musicPlayer = GameObject.FindObjectOfType<MusicPlayer>();
        if (musicPlayer)
        {
            float volume = PlayerPrefsManager.GetMasterVolume();
            musicPlayer.SetVolume(volume);
        }
        else
        {
            Debug.LogWarning("can't set the volume");
        }
	}
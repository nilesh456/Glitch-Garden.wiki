in (MusicManager.cs)

public AudioClip[] levelAudioManagerArray;

private AudioSource audioSource;

void Awake ()
{
  DontDestroyOnLoad (gameObject);
  Debug.Log ("music loaded : " + name); 
}

void Start ()
{
  audioSource = GetComponent<AudioSource> ();
}

void OnLevelWasLoaded (int level)
{
  AudioClip thisLevelMusic = levelAudioManagerArray[level];
  Debug.Log ("Playing Clip : " + thisLevelMusic);
  if (thisLevelMusic)                                         // if there is any music attached
  {
    audioSource.clip = thisLevelMusic;
    audioSource.loop = true;
    audioSource.Play ();
  }
}


 --- Menus, options and Music
in (LevelManager.cs)

void Start ()
{
  If (autoLoadNextLevelAfter == 0)
  {
    Debug.Log ("Level auto load disabled");
  }
  else 
  {
    Invoke ("LoadNextLevel", autoLoadNextLevelAfter);
  }
}
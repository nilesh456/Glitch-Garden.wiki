Using UnityEngine.UI;

public float levelSeconds = 100;

private Slider slider;
private AudioSource audioSource;
private bool isEndOfLevel = false;
private LevelManager levelManager;
private GameObject winLabel;

void Start ()
{
  slider = GetComponent<Slider>();
  audioSource = GetComponent<AudioSource>();
  levelManager = GameObject.FindObjectOfType<LevelManager>();
  FindYouWin ();
  winLabel.SetActive (false);
}

void FindYouWin ()
{
   winLabel = GameObject.Find ("You Win");
  if (!winLabel)
  {
    //
  }
}

Void Update ()
{
  slider.value = Time.timeSinceLevelLoad / levelSeconds;
  bool timeIsOut = (Time.timeSinceLevelLoad >= levelSecond);
  if (timeIsOut && !isEndOfLevel)
  {
    audioSource.Play();
    winLabel.SetActive (true);
    Invoke ("LoadNextLevel", audioSource.clip.length);
    isEndOfLevel = true;
  }
}

void LoadNextLevel ()
{
  levelManager.LoadNextLevel ();
}

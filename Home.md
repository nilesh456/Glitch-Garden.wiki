Welcome to the Glitch-Garden wiki!

 --- Making Splash screen
// in this we are making a screen which is going to holg the screen for some time and then going to load the start screen
// we are going to create 2 scenes in that we are going to make the splash screen to take few second and then load the start screen
 -- creating a game object called level manager
 -- then adding a level manager script to it.

in (LevelManager.cs)
public float autoLoadNextLevelAfter;

void Start ()
{
  Invoke ("LoadNextLevel", autoLoadNextLevelAfter);
}

Public Void LoadNextLevel ()
{
  Application.LoadLevel (Application.LoadedLevel + 1);

}


 --- Scaling and Aspect Ratio 


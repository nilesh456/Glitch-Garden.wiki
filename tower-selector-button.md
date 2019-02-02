// in this we have to make our defender to be selected from the game screen.
// so that they can be put into the game when needed and also can be added rapidally.
// add empty gameobject in it add a quad and 4 empty game object.
in (Button.cs)

private Button[] buttonArray;

void Start ()
{
  buttonArray = GameObject.FindObjectOfType<Button>();
}

private void OnMOuseDown ()
{
  foreach (Button thisButton in buttonArray)
  {
    thisButton.GetComponent<SpriteRenderer>().color = Color.Black;
  }
  
  selectedDefender = defenderPrefab;
  GetComponent<SpriteRenderer>().color = Color.white;
}

// now we need to link the prefabs to the button and set a static.
// why a static? because outside of the button class it's only one of them in the whole game in this class.
// button class is the only palce to save it  because we will have only one defender selected.

public GameObject defenderPrefab;
Public static GameObject selectedDefender;


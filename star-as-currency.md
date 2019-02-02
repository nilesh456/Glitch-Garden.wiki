in (Defender.cs)

private StarDispaly starDisplay;

void Start ()
{
  starDisplay = GameObject.FindObjectOfType<StarDisplay>();
}

Public void AddStars (int amount)
{
  starDisplay.AddStars (amount);
}


in (StarDisplay.cs)
using UnityEngine.UI;

private Text myText;
private int stars = 0;

void Start ()
{
  myText = GetComponent<Text>();
}

public void AddStars (int amount)
{
  stars += amount;
  UpdateDisplay ();
}

void UseStars (int amount)
{
  stars -= amount;
  UpdateDisplay ();
}

private void UpdateDisplay ()
{
  myText.text = stars.toString ();
}

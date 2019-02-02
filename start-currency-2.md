in (Defender.cs)
public int starCost = 100;          // it the cost of denfender to be live/get on the game display.

in (StarDisplay.cs)
private int stars = 100;
public enum Status {SUCCESS, FAILURE}

void Start ()
{
  UpdateDisplay();
}

Public Status UseStars (int amount)
{
  if (stars >= amount)
  {
    stars -= amount;
    UpdateDisplay();
    return Status.SUCCESS;           // this means return success if there is enough star to palce a defender on the scene
  }
  return Status.FAILURE;
}

in (DefenderSpawner.cs)

private void OnMouseDown ()
{
  int defenderCost = defender.GetComponent<Defender>.starCost;
  if (starDisplay.UseStars(defenderCost) == StarDispaly.Status.SUCCESS)
  {
    SpwanDefender (rounderPos, defender);
  }
  else
  {
    Debug.Log ("Insufficent stars");
  }
}

void SpwanDefender (Vector2 rounderPos, GameObject defender)
{
  Quaternion rot = Quaternion.identity;
  GameObject newDefender = Instantiate(defender, roundedPos, rot) as GameObject;
  newDefender.transform.parent = defenderParent.transform;
}
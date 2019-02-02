// in this we are going to spawn our defender from the button.
// and grid them to exact the position at of center of the collider or the place space.
in (DefenderSpawner.cs on coregame)

public Camera MyCamera;

private GameObject defenderParent;

void Start ()
{
       
  defenderParent = GameObject.Find("Defenders");
        
  if (!defenderParent)
  {
    defenderParent = new GameObject("Defenders");
  }
		
	
}

private void OnMouseDown ()
{
  Vector2 rawPos = CalculateWorldPointOfMouseClick ();
  vector2 roundedPos = snapToGrid (rawPos);
  GameObject defender = Button.SelectedDefender;
  Quaternion rot = Quaternion.identity
  GameObject newDefender = Instantiate (defender, roundedPos, rot) as GameObject;
  newDefender.transform.parent = defenderParent.transform;
}

// now we need to calculate the world space unit of the mouse click event.
... "input.mousePositions" returns the pixel coordiante of click on the game. 
... "camera.ScreenToWorldPoint" is the method that translates the pixes coordinates of the mouse click into the space world unit.
--- also we are using the orthographic camera so perspective doesn't matter much and also distance from the camera doesn't matter either.
 
Vector2 CalculateWorldPointOfMouseClick ()
{
  float mouseX = Input.mousePosition.x;
  float mouseY = Input.mousePosition.y;
  float distanceFromCamera = 10f;

  Vector3 weirdTriplet = new Vector3 (mouseX, mouseY, distanceFromCamera);
  Vector2 worldPos = myCamera.ScreenToWorldPoint (weirdTriplet);

  return worldPos;
}

// now we need to calculate the position exact to the middle of the every play space or either the square box.

Vector2 SnapToGrid (Vector2 rawWorldPos)
{
  float newX = Mathf.RoundToInt (rawWorldPos.x);
  float newY = Mathf.RoundToInt (rawWorldPos.y);

  return new Vector2 (newX, newY);
}
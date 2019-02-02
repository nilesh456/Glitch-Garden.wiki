in (Shooter.cs)

private Animator animator;
private Spawner myLaneSpawner;

void Start ()
{
  animator = GameObject.FindObjectOfType<Animator>();

  SetMyLaneSpawner ();
}

void Update ()
{
  if (IsAttackerAheadInLane())
  {
    animator.SetBool ("IsAttacking", true);
  }
  else 
  {
    animator.SetBool ("IsAttacking", false);
  }
}

void SetMyLaneSpawner ()    // this will lust look through all the spawners and set myLaneSpawner if found
{
  Spawner[] spawnerArray = GameObject.FindObjectOfType<Spawner>();
  foreach (Spawner spawner in spawnerArray)
  {
    if (spawner.transform.position.y == transform.position.y)
    {   
      myLaneSpawner = spawner;
      return;
    }
  }
  Debug.LogError (name + "can't find spawner in lane");
}

bool IsAttackerAheadInLane()
{
  if (myLaneSpawner.transform.choldCount <= 0)
  {
    return false;
  }

  foreach (Transform attacker in MyLaneSpawner.transform)
  {
    if (attcker.transform.position.x > transform.position.x)
    {
      return true;
    }
  }
  return false;                            // attacker in lane but behind us
}
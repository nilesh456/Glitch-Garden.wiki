in (Attack.cs)

[Tooltip ("average number of times attacker are seen")]
public float SeenPerSeconds;


in (Spawner.cs)

public GameObject[] attackerPrefabArray;

void Update ()
{
  foreach (GameObject thisAttacker in attackerPrefabArray)
  {
    if (isTimeToSpawn (thisAttacker))
    {
      Spawn (thisAttacker);
    }
  }
}

void Spawn (GameObject myGameObject)
{
  GameObject myAttacker = Instantiate (myGameObject) as GameObject;
  myattacker.transform.parent = transform;
  myAttacker.transform.position = transform.position;
}

bool IsTimeToSpawn (GameObject attackerGameObject)
{
  Attack attack = GameObject.GetComponent<Attack>();
  float meanSpawnDelay = attack.seenPerSeconds;
  float spawnsPerSeconds = 1/meanSpwanDelay;
  if (Time.deltaTime > meamSpawnDelay)
  {
    Debug.LogWarning ("spwan rate capped by frame rate");
  }
  
  float threshold = spawnsPerSeconds * Time.deltaTime / 5;
  if (Random.value < threshold)
  {
    return true;
  }
  else 
  {
    return false;
  }
}
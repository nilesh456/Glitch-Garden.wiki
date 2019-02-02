in (LoseCollider.cs)

private LevelManager levelManager;

void Start ()
{
  levelManager = GameObject.FindObjectOfType <LevelManager>();
}

void OnTriggerEnter2D (Collider2D collider)
{
  levelManager.LoadLevel ("loose");
}
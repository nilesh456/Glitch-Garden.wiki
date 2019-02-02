// the changes around the script is to show that we are going to create a empty game object.
// this game object will work as a parent class for the projectiles to be spawned under it.

in (Shooter.cs)

private GameObject projectileParent;

void Start ()
{
  projectileParent = GameObject.Find("Projectile");
  if (!projectileParent)
  {
    projectileParent = new GameObject ("Projectile");
  }
}
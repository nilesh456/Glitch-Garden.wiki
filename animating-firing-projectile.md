in (Shooter.cs)

public GameObject projectile;

private void Fire ()
{
  GameObject newProjectile = Instantiate(projectile) as GameObject;
  newProjectile.transform.parent = projectileParent.transform;            // when we call a fire method it should instantiate a new projectile projected to Projectile parent.
  newProjectile.transform.position = gun.transform.position;
} 

// for destroying the projectiles, create a empty game object add a box collider to it and a script
in (shredder.cs)

void onTriggerEnter2D (Collider2D collider)
{
  Destroy (collider.gameObject);
}

 
 --- seprate attack and fire states
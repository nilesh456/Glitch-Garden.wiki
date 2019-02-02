// different approaches to 2D projectile animations
.. using a diifernt animations for each start columns.
.. create/modify animation from script.
.. do all transitions from script.

// so how to move the object with the help of script
// for this we need to create a physics engine that will carry out the movement through the script.
in (Projectile.cs)

public float speed, damage;

void Update ()
{
  transform.Translate (vector3.right * speed *Time.dealtaTime);
}
// now we need to make them spin through the animation.

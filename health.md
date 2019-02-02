// in this we are going to make a separate component for the health.
in (Attack.cs) we are going to deal with the damage

public void StrikeCurrentTarget (float Damage)
{ 
  if (currentTarget)             
  // this will evalute that if the current target is actually having the health components or not.
  // if there is no current target then it will ignore the place and go on further to deal with the current target.
  { 
  Health health = currentTarget.GetComponent<Health>();         
  // so we have taken the health from the current target.
  // now the ques is that is we are having a currentTarget and a health on the current target.
   if (health)
   {
      health.DealDamage (damage);
   }
  }
}

// as we have deal with the health and destroy the game object.
// now have to move the attacker if there is no any defender in front of them.
// simply we are going to move our attacker when he destroys the game object.
in (Attack.cs)

private Animator anim;

void Start ()
{
  anim = GetComponent<Animator>();
}

Void Update ()
{ 
  if (!currentTarget)
  {
    anim.SetBool ("IsAttacking", false);
  }
}

in (Health.cs) we are going to deal with the health

public void DealDamage (flaot damage)
{
  health -= damage;                      
  // this includes that if we are going to deal damage when the defender is going to have health in -ve.
  if (health < 0 )
  {
     // triger the death through animation.
     DestroyObject ();
  }
}

// now health needs to signal the destroy game object if the health goes to 0
public void DestroyObject ()
{
  Destroy(gameObject);
}


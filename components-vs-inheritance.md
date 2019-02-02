// the basic difference b/w the components and inhertitance is that instead of sharing code b/w two classes by having them inherit from the same class.
// we do so by having them both own an instances of the same class.
// now create a script for every attacker and defender to have some of the specila behaviour.
// these behaviour are used as triggering object in script while colliding with some other object.
in (Fox.cs)

// if fox is always relay on the attacker there is an anitation. 
[RequireComoponent (typeof (Attack))]       
// as attack is always attached to the attacker.Which is Specialization of the fox Attack behaviour
// it is a protection mechanism which will allow unity to check the fox inspector that is it having an attack component or not 
// if not then it will add attack component automatically.

private Animator anim;
private Attack attack;

void Start ()
{
  anim = GetComponet<Animator>();
  attack = GetComponent<Attack>();
}

void OnTriggerEnter2D (Collider2D collider)       
// the message is being called beacuse it has been collided.
// here the oject by which our fox is collided id the grave stone which is "collider" here.
{
  GameObject obj = collider.gameObject;           
// so we need to create a GameObject which will take the grave stone.
// and "obj" is the object that it has been collided with.
// when the fox hit the grave stone then the "obj" will be the main object that has been collided.
// we only need to do all this thing if only we are collided with the grave stone.
// and if collided with any other object we will do nothing.
  // leave the method if not colliding with the defender.
  if (!obj.GetComponent<Defender>())               
     // as grave stone will have the defender component in it. 
  {
    return;
  }
  debug.log ("Fox collided with" + collider);
  if (obj.GetComponent<Stone>())                   
  // if our object is going to collide with the component having stone then it will trigger the jump animator.
  {
    anim.SetTrigger ("JumpTrigger");
  }
  else
  {
    anim.SetBool ("IsAttcking", true);
    attack.Attck (obj);
  }
}

in (Attack.cs)

// here the basic difference b/w the StrikeCurrentTarget and Attack is that
.. Attack put the attack into the attack mode whereas StrikeCurrentTarget called from the animator at time of the actual attack.

private GameObject currentTarget;       
// attack is always going to keep the track of the target who is he supposed to be attacking.

public void Attck (Gameobject obj)
{
  currentTarget = obj;                  
   // fox is hit the stone and passed the stone in here as the object
}
// now we need to trigger the animator for special behaviour. 

in (Lizard.cs)
[RequiredComponent (typeof (Attack))]

private Animator anim;
private Attack attack;

void Start ()
{
  anim = GetComponent<Animator>();
  attack = GetComponent<Attack>();
}

void OnTriggerEnter2D (Collider2D collider)
{
  GameObject obj = collider.gameObject;

  if (!obj.GetComponents<Defender>())
  {
    return;
  }
  anim.SetBool("IsAttacking", true);
  attack.Attck (obj);
}
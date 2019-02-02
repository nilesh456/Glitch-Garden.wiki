// we have to add colliders to our attackers so that he could behave as a trigger object.
in (Attack.cs)  // in this script we have to add rigidBoby to the attackers 

void Start ()
{
  Rigidboby2D myRigidbody = gameObject.AddComponent<RigidBody2D>();
  myRigidbody.isKinematic = true;
}

void OnTriggerEnter2D ()
{
  debug.log (name + "trigger enter");
}

in (Defender.cs)

void OnTriggerEnter2D ()
{
  debug.log (name + "trigger enter");
}
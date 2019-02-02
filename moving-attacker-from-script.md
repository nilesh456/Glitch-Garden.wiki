in (Attack.cs)

Range [(-1f, 1.5f)]public float walkSpeed;

void Update()
{
  transform.Translate (vector3.left * walkSpeed * Time.deltaTime);                   
// translate is used to move the transform in the direction and distance of translation.
}

                                                   
                               
in (projetile.cs)
void OnTriggerEnter2D (Collider2D collider)
{
  Attack attack = collider.gameObject.GetComponent<Attack>();
  Health health = collider.gameObject.GetComponent<Health>();
  if (attack && health)
  {
    health.DealDamage(damage);
    Destroy (gameObject);
  }
}

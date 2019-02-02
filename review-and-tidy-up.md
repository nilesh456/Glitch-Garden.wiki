in (Stone.cs)
 private Animator animator;


    
    void Start()
    {
        animator = GetComponent<Animator>();
    }

    void Update()
    {
        
    }

    void OnTriggerStay2D (Collider2D collider)
    {
        Attack attack = collider.gameObject.GetComponent<Attack>();
        if (attack)
        {
            animator.SetTrigger("IsAttacking");
        }
       
    }
 
 --- play testing and tuning
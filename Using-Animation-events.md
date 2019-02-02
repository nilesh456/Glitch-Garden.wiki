// in this we are going to work with the animation events.
// and also going to know what is this and why we use it ?
// in this we are also going to see which methods can be called and which can't.
// also going to work on the speed of the attackers by script.
// we are also going to add "wishful" method.

// the power of animation clips can be increased by using animation events.
// it allows you to call functions in the object's script at specified point in the timeline.
// it can be used in the animation as "add event" in the animation panel.
// which allow to call certain functions and also aloow to pass the parameters.
// which can be used to deal with speed, damage and many other things.
// the parameters can be float, string, int, object, reference, or an AnimationEvent object.

in (Attack.cs)

public void SetSpeed (float speed)
{
  currentSpeed = speed;
}

public void StrikeCurrentTarget (float Damage)
{
  debug.log (name + "caused damage : " + damage);
}
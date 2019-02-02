 --- Introducing PlayerPrefab

// in this we are going to use the concept of player prefs, which by mean helps us to short out some problem regarding our option menu.
// just like aur volume button in option, how many levels has been unloked and many on.
// these are all the basic concept of player prefs and also going to know about the limitations of player prefs.
// and also getting some concept about the providing of our own wrapper class and then going to create a playerprebsmanager.cs static wrapper

// playerprefs are used to store and accesses player preferences b/w game sessions.
// the static funtions which we can used in playerprefs are (getint, getfloat, getstring, setint, setfloat, setstring)

 -- limitations
- can be slow to read and write 
- max file size is 1mb
- only supports float, int, string (no bool,etc)
- we can't go to much creative on it

// what we are going to do is to put a wrapper class on it.
- we are going to centarlize all the playerprefs read/write.
- we are going to make that class static so that it can be available from anywhere.
- this is going to allow us checking and error handling.
- this is going to be much safer and clearer.

// the concer of using player prefs from anywhere is that how we are going to know about the types we have set in the player prefs.
// we can ask haskey.
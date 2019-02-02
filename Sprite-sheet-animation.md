// sprite sheets are the frames of the animation 
// the other types of animation are the (bone based and sprite sheet/atlas)

 --- how to calculate the slice grid in sprite editor
// grid sheets usually don't have pading on it.
// grid width = image width/columns
// grid height = image height/rows

// we have created a empty game object called lizard.
// added a sprite renderer on it with animator in it.
// then made a animation clip with droping all the sprirte sheets of lizard.


 --- Ratio math primer


 --- world space ui canvas

 --- the animation controller

 --- texture size and compression
- mip mapping
// it is a technique where an original high resolution texture map is scaled and filtered into multiple resolution within the texturte files.
// it takes 33% of more space, but are much faster
// not needed if we are at a fixed distance

- prevention from the fuzzy images 
// check your sprite size in pixels.
// look at the max xor y dimensions
// ensure your textures "max size" is larger.
// OR compact your sprite sheets.
// you can leave compression on tough

 --- 2D bone based animation


 --- aninmtaing our lizard
     animating our cactus
     animating them as defenders (cactus, gnome, grave stone, star trophy)
     animate thema as attackers (lizard, fox)
     projectile animation
     unity remote app
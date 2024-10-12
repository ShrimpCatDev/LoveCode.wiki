# newSprite(variable, image, type, width, height)
Creates a new sprite at the end of a table.
* variable - the sprite variable (a table)
* image - the path to the image (a string for the path that leads to the image, such as "assets/player.png")
* width, height - the width and height of the sprite (for collisions, leave blank if you want the hitbox to be the same size as the sprite's image)

# deleteSprite(variable, index)
Deletes a sprite from a table.
* variable - the table that contains the sprite
* the index of the sprite in the table that is to be removed

# drawSprites(variable)
Draws all the sprites contained in a table
* variable - the variable that contains the sprites to draw

# updateSprites(variable)
Updates all the sprites contained in a table (or else they would be frozen!)
* variable - the variable that contains the sprites to update

# moveSpriteWithButtons(var,vx,vy,index)
Moves a sprite using the keyboard (no controller support yet :P)
* var - the table where the sprite to be moved is
* vx, vy - the speed to move the sprite (in pixels)
* index - the index of the sprite if there are multiple sprites in the variable (leave blank if you want to just use the newest sprite created within that variable)

# setSpritePosition(var,x,y,index)
* var - the table where the sprite to be moved is
* x,y - the position to move the sprite
* index - the index of the sprite if there are multiple sprites in the variable (leave blank if you want to just use the newest sprite created within that variable)


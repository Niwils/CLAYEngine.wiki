The PlayerCamera object shows the map to the player window. It performs the mathematical transformations between the model tiles and the user display/click coordinates (due to the 3D-isometric nature of the game).

## Tiles sprite specification
The lowest sprite level the game model has represents an ITile concrete element. Hence, these tiles have the following specification (full scale zoom):
- 414-pixel width by 212-pixel height floor footprint;
- To represent the height of the element a sprite can be higher than 212 pixels. Hence, an offset is provided allowing to determine the center of the floor footprint vs the center of the sprite;

## Referentials
The PlayerCamera uses up to four referentials to transform the coordinates from/to the camera point-of-view to/from the game 2D array of tiles. <TODO> shows how the different referentials relate: 
- The Window refertential, which is a 2D matrix with the origin at the top left corner of the player window
- The Camera referential, which is a 2D matrix with the origin at the center of the player window
- The Virtual referential, which a 2D matrix with the origin at the center of the sprite map
- The Model referential, which is the game model 2D matrix (world).
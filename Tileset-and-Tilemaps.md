The Tileset that comes with the addon should work for most cases, you can edit it or change the sprite sheets as you like. Some aseprite files are included.

## Tileset Terrains

Only "Match Corners and Sides" are supported. They don’t need a specific name or any custom data, what matters is the bit placements and that they are placed on the first layer in the Tilemap (layer 0). 

## Tileset Custom Data Layers

### auto (bool)

Will make the tile replace the default terrain behavior (Also must be placed on Tilemap layer 0). Deletes walls when the tile has a neighbor, making them only be placed on the borders of the map. It’s quicker to use but limits the kind of maps you can make.

### no_floor (bool) and no_ceil (bool)

Deletes the floor or ceiling on any tile it’s placed.

### floor_id (int) and wall_id (int)

Changes the mesh that will be used from the map theme corresponding array. The number you set will act as an index, anything less than 0 will chose at random.

### custom scene ids

Any further custom data must be int type, you can have as many as you want. They will be used to place custom scenes from the map theme, and can be placed in any layer except 0, in any order. The name will match a node from the map theme collections, the value will match the index. The index starts from 1, since 0 is the default.

## Tilemap Layers

As stated, the layer 0 must be exclusive to terrains, but any extra layers can be used for the custom properties and custom scene placement. You can stack as many as you want.

## Multiple Tilemaps

The root scene can be any node, only the child nodes will be used for the Tilemaps. Each Tilemap you add will be a vertical level when converted to 3D, the height works the same as the z-index order, meaning it's inverted to what you see on the Scene Tree (The top one will be the bottom 3D level). The actual z-index property doesn't affect anything, only the position in the Scene Tree

## Recommended Tilemap Layer Setup

0. Base layer: Only terrains and auto
1. Floor type: Only floor_id tiles, you can make the layer z index to -1 so it only shows when you are placing them
1. Wall type: Same as before
1. Mod: Any property that modifies the tile like no_floor and no_ceil. You can also use this layer for scene placement, since in most cases you don’t want to put objects on no_floor tiles
1. Collections: From here on, use them for any custom scene placement you need 

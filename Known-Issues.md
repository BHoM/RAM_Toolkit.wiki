
## Wall Modeling

Walls must be modeled as below, walls with internal cutouts not modeled as openings will cause issues when pushing to RAM:
![RAM Wall Modeling Conventions](https://user-images.githubusercontent.com/6752345/50924642-0868f900-1405-11e9-8efc-f99e64528f31.png)

## Floor Modeling

Floor Slabs With Shared Edges can cause errors in RAM due to duplicated slab edges. In RAM, these duplicated slab edges may not appear, although going into the slab edge edit interface (delete, move, etc) makes them visible, allowing you to delete invisible edges, after which point those edges will work. Recommended way to handle this is to minimize shared slab edges.

Openings are created as slab edges which can then be used to trace to create openings. This is because the API method for Adding Openings is not implemented in RAM. Feature to be added if made available in the RAM API in future releases.

Decks must be added manually. Again, this is due to an API method for adding slab perimeters not being implemented at this time. Feature to be added if made available in the RAM API in future releases.
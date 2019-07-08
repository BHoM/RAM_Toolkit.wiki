## Column Modeling

Columns should be modelled split at all levels as they would be in RAM. Columns modeled across multiple levels will cause inaccuracies and/or errors.

## Wall Modeling

Walls must be modeled as below, walls with internal cutouts not modeled as openings will cause issues when pushing to RAM:
![RAM Wall Modeling Conventions](https://user-images.githubusercontent.com/6752345/50924642-0868f900-1405-11e9-8efc-f99e64528f31.png)

## Floor Modeling

Floor Slabs should be modeled as slab edges would be modeled in RAM. This means one planar panel per floor, with a single closed polycurve representing the external edge and all internal loops as openings.

Openings are created as slab edges which can then be used to trace to create openings. This is because the API method for Adding Openings is not implemented in RAM. Feature to be added if made available in the RAM API in future releases.

Decks must be added manually. Again, this is due to an API method for adding slab perimeters not being implemented at this time. Feature to be added if made available in the RAM API in future releases.
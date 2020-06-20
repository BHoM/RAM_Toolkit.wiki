## Levels

Pushing to RAM requires levels as part of the push, corresponding to the RAM levels to be used where all major framing elements occur.

## Column Modeling

Columns should be modelled split at all levels as they would be in RAM. Columns modelled across multiple levels will cause inaccuracies and/or errors.

## Wall Modeling

Walls must be modelled as below, walls with internal cutouts not modeled as openings will cause issues when pushing to RAM:
![RAM Wall Modeling Conventions](https://user-images.githubusercontent.com/6752345/50924642-0868f900-1405-11e9-8efc-f99e64528f31.png)

## Floor Modeling

Floor Slabs should be modelled as slab edges would be modelled in RAM. This means one planar panel per common floor extents, with a single closed polycurve representing the external edge and all internal loops as openings. A region union or similar operation is recommended before sending floors to RAM, as this automates the process of gathering overlapping / common edge panels and joining into them into a single panel extents.

Decks must be added manually. Again, this is due to an API method for adding slab perimeters not being implemented at this time. Feature to be added if made available in the RAM API in future releases.
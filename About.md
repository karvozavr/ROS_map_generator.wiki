This is how generation is being done:
* Generate set of rooms of random size.
* Separate rooms using separation steering
* Delete half of rooms to create the free space
* Create a relative neighborhood graph of those rooms
* Connect every pair of rooms, that has an edge in the graph with corridor.
* Render the rooms and save the resulting environment map to `map_server` compatible format (`pgm + YAML`).
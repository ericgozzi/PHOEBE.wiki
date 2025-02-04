# Cellular Automata

In order to run the cellular automata needs a [terain](#terrain), an [alive scheme](#alive-scheme) and a [blueprint](#blueprint)






## Cellular Automata
![](./images/cellular_automata.png)

### Inputs
- `grid`: connect the chunks output from the [terain generator](#terrain-generator) generator component.
- `cell_height`: define the cell height of the cellular automata.
- `blueprint`: connect the bluebprint component from the [blueprint](#blueprint) component.
- `run_cellular_automata`: toggle to true to start evolving.

### Outputs
- `organism` : the organism object evolved, it needs to be connected to the visualize orgnism component.

## Terrain Generator
![](./images/terrain_generator.png)

### Inputs
- `size_x`: size of the cell along the x-axis.
- `size_y`: size of the cell along the y-axis.
- `extent_x`: number of cells along the x-axis.
- `extent_y`: number of cells along the y-axis.

### Outputs
- `terrain`: grid of the terrain for visualization purposes on the rhio viewport.
- `chunks`: individual cells of the terrain, needed for the [Celular Automata](#cellular-automata-1) and the [Alive Scheme](#alive-scheme).

## Alive Scheme
![](./images/create_alive-scheme.png)

### Inputs
- `chuks`: coming from the [terrain generator](#terrain-generator) component.
- `points`: points from a Grasshopper native Point component. To make a Cell alive it needs to be places inside on of the cell of the terrain.

### Ouputs
- `alive_schem`: an alive scheme object neede by the [cellular automata](#cellular-automata-1) component

## Blueprint
![](./images/create_blueprint.png)

## Floor
![](./images/create_floor.png)





# Marching Cubes





# Pannustheka



# Visualization


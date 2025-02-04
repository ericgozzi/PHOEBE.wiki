# Cellular Automata

In order to run the cellular automata needs a [terain](#terrain), an [alive scheme](#alive-scheme) and a [blueprint](#blueprint)

## Cellular Automata
![](./images/cellular_automata.png)

### Inputs
- `grid`: connect the chunks output from the [terain](#terrain) generator component.
- `cell_height`: define the cell height of the cellular automata.
- `blueprint`: connect the bluebprint component from the [blueprint](#blueprint) component.
- `run_cellular_automata`: toggle to true to start evolving.

### Outputs
- `organism` : the organism object evolved, it needs to be connected to the visualize orgnism component.

## Terrain
![](./images/terrain_generator.png)

## Alive Scheme
![](./images/create_alive-scheme.png)

## Blueprint
![](./images/create_blueprint.png)

## Floor
![](./images/create_floor.png)


Heightmap Offset Functions are the current theory to generate continents and to designate biomes, elevation, townplacement, and more.

## Sectioned Function Method

One idea to generate land and sea areas is to use a 3 part system where a section of pixels on the heightmap are first targeted with a square. Then a section of the pixels are masked with a shape stretched to fill the selection, such as a circle or a diamond. Finally the positions of the points are mapped to a function such as an upside down parabola to get the desired offset result. Those values are then written to the heightmap only within the targeted and masked pixels.

One problem with this approach involves artifacts that can form from rough transitions between masked pixels and surrounding area. This could be mitigated by smoothing the heightmap out.

## Pinch Gravity Method

Another idea is to create "pinch points" that are either positive or negative with different intensities. Then each pixel on the map would measure the influence from those pinch points using a formula similar to universal gravitation but where negative and positive points counteract each other.
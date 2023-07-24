### How it works
A polymer-grafted hybrid material can be decomposed into two basic components: polymer grafts and the hard/soft substrate, which is the core structure of
polyGraft. To generate the position of the hybrid nanostructure, which is essentially a collection of the spatial coordinates of all grafts and the substrate, coordinate transformation (translation and rotation) must be carried out on a reference polymer graft, satisfying specific grafting density (uniform grafting or random grafting). For the topology generation of the hybrid nanostructures, apart from the topology of the graft and substrate, the cross terms between them need to be added, for example, bonds between grafting atoms of the grafts and the substrate atoms to be grafted. The generation steps can be summarized as:
1. Generate the lattice of a hard substrate, e.g., a gold nanoparticle; or a polymer as a soft substrate (for bottlebrush polymers)
2. Determine the positions of grafting points based on the grafting density
3. Loop over each grafting point:
   - find the normal vector at the grafting point
   - find the rotation and translation matrix
   - transform the reference graft to the desired place

4. Save the coordinates of the system
5. Generate and save the corresponding topology

### When to use it
If polymer brushes are of interest and are composed by grafting polymers to a hard/soft substrate (crystal lattice or a polymer). It is especially beneficial to use for the generation of hybrid systems for high throughput simulations purposes, wherein polymer chain length/composition, grafting density/distribution, substrate composition, and curvatures are the central objectives. 

### Examples in use
Please see the [user guide page](https://github.com/nanogchen/polyGraft/wiki/User-Guide) for extensive examples of generation.
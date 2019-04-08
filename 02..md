### Learning how to Use GMSH
_February 11, 2019_

I followed the the rest of the GMSH tutorial provided by the Applied Modeling and Computation Group (AMCG), which gave a good overview of various ways to create and edit geometry and meshes in GMSH.  And was able to create this 3D mesh of a cylinder-like object with a hold down the middle of it. This was easily created by using the GMSH extrude tool on two 2D rectangles which were extruded around an axis. I also did basic functions, such as creating simple geometry and creating surfaces, which connect the geometry, in the script that describes each GMSH file. The different colors on the cylinder represent different groups of geometry, which is what occurs when extruding or transforming the mesh in various ways.
![Cylinder Mesh](https://github.com/emileerei/MeshIntersection/blob/master/assets/screenshot2.png)
![Solid Cylinder](https://github.com/emileerei/MeshIntersection/blob/master/assets/screenshot3.png)

I was also playing around with a simple rectangular prism and the “Prescribed mesh size at point” which basically changes the size of the point. By making this number small, 0.1, when creating a 3D mesh there are more tetrahedra than if I make this number larger, 1. Below are the comparisons between making the size = 0.1 and size = 1. There is another way to achieve this effect, but instead of changing the actual geometry, it just change each of the element sizes with respect to the element size that was defined when creating the points. From the few tutorials I have followed it has been advised against, but I’m not completely sure why.

Both photos below are 2D meshes with a point size of 1(top) and 0.1(bottom), and on the right are 3D meshes with a point size of 1(top) and 0.1(bottom). The triangle elements are colored red and the tetrahedral elements are a dark blue.
![2D Meshes](https://github.com/emileerei/MeshIntersection/blob/master/assets/screenshot4.png)
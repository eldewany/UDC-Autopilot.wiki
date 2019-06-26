The first step when using the direct stiffness method is to identify the individual elements which make up the structure.

![](https://upload.wikimedia.org/wikipedia/commons/5/52/DSMImage1.png)

Once the elements are identified, the structure is disconnected at the nodes, the points which connect the different elements together.

![](https://upload.wikimedia.org/wikipedia/commons/a/ae/DSMImage2.png)

Each element is then analyzed individually to develop member stiffness equations. The forces and displacements are related through the element stiffness matrix which depends on the geometry and properties of the element.

A truss element can only transmit forces in compression or tension. This means that in two dimensions, each node has two degrees of freedom (DOF): horizontal and vertical displacement. The resulting equation contains a four by four stiffness matrix.
![](https://wikimedia.org/api/rest_v1/media/math/render/svg/3fc2a1cec439092f5b646a5f80b79736a30e527b)


A frame element is able to withstand bending moments in addition to compression and tension. This results in three degrees of freedom: horizontal displacement, vertical displacement and in-plane rotation. The stiffness matrix in this case is six by six.

![](https://wikimedia.org/api/rest_v1/media/math/render/svg/9639e75070635307384cee25e0af9c661db8949e)

Other elements such as plates and shells can also be incorporated into the direct stiffness method and similar equations must be developed.
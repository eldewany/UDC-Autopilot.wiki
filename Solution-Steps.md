The first step when using the direct stiffness method is to identify the individual elements which make up the structure.

DSMImage1.png

Once the elements are identified, the structure is disconnected at the nodes, the points which connect the different elements together.

DSMImage2.png

Each element is then analyzed individually to develop member stiffness equations. The forces and displacements are related through the element stiffness matrix which depends on the geometry and properties of the element.

A truss element can only transmit forces in compression or tension. This means that in two dimensions, each node has two degrees of freedom (DOF): horizontal and vertical displacement. The resulting equation contains a four by four stiffness matrix.

{\displaystyle {\begin{bmatrix}f_{x1}\\f_{y1}\\f_{x2}\\f_{y2}\\\end{bmatrix}}={\begin{bmatrix}k_{11}&k_{12}&k_{13}&k_{14}\\k_{21}&k_{22}&k_{23}&k_{24}\\k_{31}&k_{32}&k_{33}&k_{34}\\k_{41}&k_{42}&k_{43}&k_{44}\\\end{bmatrix}}{\begin{bmatrix}u_{x1}\\u_{y1}\\u_{x2}\\u_{y2}\\\end{bmatrix}}} {\begin{bmatrix}f_{{x1}}\\f_{{y1}}\\f_{{x2}}\\f_{{y2}}\\\end{bmatrix}}={\begin{bmatrix}k_{{11}}&k_{{12}}&k_{{13}}&k_{{14}}\\k_{{21}}&k_{{22}}&k_{{23}}&k_{{24}}\\k_{{31}}&k_{{32}}&k_{{33}}&k_{{34}}\\k_{{41}}&k_{{42}}&k_{{43}}&k_{{44}}\\\end{bmatrix}}{\begin{bmatrix}u_{{x1}}\\u_{{y1}}\\u_{{x2}}\\u_{{y2}}\\\end{bmatrix}}

A frame element is able to withstand bending moments in addition to compression and tension. This results in three degrees of freedom: horizontal displacement, vertical displacement and in-plane rotation. The stiffness matrix in this case is six by six.

{\displaystyle {\begin{bmatrix}f_{x1}\\f_{y1}\\m_{z1}\\f_{x2}\\f_{y2}\\m_{z2}\\\end{bmatrix}}={\begin{bmatrix}k_{11}&k_{12}&k_{13}&k_{14}&k_{15}&k_{16}\\k_{21}&k_{22}&k_{23}&k_{24}&k_{25}&k_{26}\\k_{31}&k_{32}&k_{33}&k_{34}&k_{35}&k_{36}\\k_{41}&k_{42}&k_{43}&k_{44}&k_{45}&k_{46}\\k_{51}&k_{52}&k_{53}&k_{54}&k_{55}&k_{56}\\k_{61}&k_{62}&k_{63}&k_{64}&k_{65}&k_{66}\\\end{bmatrix}}{\begin{bmatrix}u_{x1}\\u_{y1}\\\theta _{z1}\\u_{x2}\\u_{y2}\\\theta _{z2}\\\end{bmatrix}}} {\begin{bmatrix}f_{{x1}}\\f_{{y1}}\\m_{{z1}}\\f_{{x2}}\\f_{{y2}}\\m_{{z2}}\\\end{bmatrix}}={\begin{bmatrix}k_{{11}}&k_{{12}}&k_{{13}}&k_{{14}}&k_{{15}}&k_{{16}}\\k_{{21}}&k_{{22}}&k_{{23}}&k_{{24}}&k_{{25}}&k_{{26}}\\k_{{31}}&k_{{32}}&k_{{33}}&k_{{34}}&k_{{35}}&k_{{36}}\\k_{{41}}&k_{{42}}&k_{{43}}&k_{{44}}&k_{{45}}&k_{{46}}\\k_{{51}}&k_{{52}}&k_{{53}}&k_{{54}}&k_{{55}}&k_{{56}}\\k_{{61}}&k_{{62}}&k_{{63}}&k_{{64}}&k_{{65}}&k_{{66}}\\\end{bmatrix}}{\begin{bmatrix}u_{{x1}}\\u_{{y1}}\\\theta _{{z1}}\\u_{{x2}}\\u_{{y2}}\\\theta _{{z2}}\\\end{bmatrix}}

Other elements such as plates and shells can also be incorporated into the direct stiffness method and similar equations must be developed.
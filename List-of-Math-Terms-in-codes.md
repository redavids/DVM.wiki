# List of Math Terms:

Note (Dr. D) all terms on here that end with .C or .hpp and so on are not math terms, but instead pieces in the software.  I can guess what some of them are doing, but guessing is not knowing.  We will eventually find out exactly what they are doing and put that on here then. 

**_PersistencePairs.C:_**


Face of a cube- A face of a cube is a lower dimensional cube that is part of the cube.  For example, an edge is a face of a square when it's one of the four edges that define the square, and the six squares that make up a hollow cube are faces of that hollow cube.  The empty set is a face of all cubes, as we discussed in a group meeting. If a cube C is not hollow, it has a 3-dimensional face-C itself.

Cubical complex- is a collection of cubes, possibly in varying dimension, such that (1) if C is a cube in the complex, the all faces of C are also in the complex, and (2) when two cubes C and D in the complex intersect, they intersect in a lower dimensional cube that is a face of both C and D. For example, If a square is in the complex, its edges and vertices are too, and two squares can intersect in an edge or a vertex or not at all. For another example, If two cubes C  and D don't intersect, then their intersection is the empty set, which is a face of every cube. 

Cell complex- Cubical and simplicial complexes are special cases of cell complexes. 

Homotopy type: the number of connected components, the number of holes of each dimension, and how they are glued together, up to transformation by continuous smushing and stretching.  The letter A has the same homotopy type as the letter O because you can continously map the points on the legs to the points they attach to on the bottom of the triangle that makes the top part of the A.  Then inflate the A until the corners of the triangle puff out like a balloon. 

Morse vector field- A discrete vector field, consisting of arrows pointing at lower-dimensional simplices, that captures the homotopy type of a cell (for us this will mean cubical) complex.  The examples in "A user's Guide to Discrete Morse Theory" are on simplicial complex

Cell value- the value assigned a cell by a discrete morse function...

Cell dimension- the dimension of a cell as an object.  If our cells are cubes, then a square is two dimensional, for example. The flat filled-in circle in the 2d plane is has the same dimension as a square.  

Cell position- this is a term specific to the code and application that we have not sorted out yet. 

Scalar path

Field path

Chain Complex Extraction

Critical Cell: 

Traversals

Vertex map

**_(SEDT)-SignedEuclideanDistanceTransform.C:_**

Signed Euclidean distance: see https://en.wikipedia.org/wiki/Distance_transform for now....

Phase value

Distance value

**_Pores.C:_**

Threshold

**_Simplify.C:_**

Persistence limit

Size limit

Persistence threshold

**_Skeleton.C:_**

Facet-(DEF) a face (see above in definition of cubical complex) of a cube of arbitrary dimension that is not contained in a higher dimensional face: for example, the facets of the hollow 3-dimensional cubes are the six squares that form it.  We can talk about facets in a cubical complex:  if an edge (in other words, a 1-dimensional cube) is part of a cubical complex but not contained in any higher dimensional cubes (like some of the edges in the cubical complex we drew on the board 3/4/16), then that edge is a facet in the cubical complex.  The vertices of that same edge are faces of the edge, but not facets.

**_VectorField.C:_**

Discrete Morse Gradient Vector Field-think of the picture we drew on the complex of triangles on the board, and the numbers. (don't worry, we'll add to this explanation soon....) 
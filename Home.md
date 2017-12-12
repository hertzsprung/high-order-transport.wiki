* [Overview of discretisation](http://www.datumedge.co.uk/publications/high-order-transport.pdf)
* [1D order of accuracy and cubicFit/highOrderFit matrix comparison](http://www.datumedge.co.uk/publications/matrix-comparison.pdf)

# Implementation plan

1. Make stencil boundary value inclusion/exclusion configurable :white_check_mark: 
2. Calculate least squares pseudo-inverse without multipliers :white_check_mark: 
3. Calculate least squares pseudo-inverse with multipliers :white_check_mark: 
4. Calculate vertices of cell faces :white_check_mark: 
5. `mapDistribute` stencil `cellVertices` across processors :white_check_mark: 
6. Translate stencil with target face centre as coordinate origin :white_check_mark: 
7. Rotate stencil with `Sf` as `x` direction :white_check_mark: 
8. Hard-code volume moments that are calculated by hand for each cell of a uniform mesh with 1×1×1 cells.  At this point I can perform convergence tests on uniform meshes. :white_check_mark: 
9. Generate collection of tetrahedra from `cellVertices`
10. Calculate volume moments for tetrahedra
11. Decompose target face into triangles
12. Translate and rotate target face into local coordinates
13. Calculate surface moments for triangles
14. Calculate weights using volume moments and surface moments

## Test cases
- solid body rotation in 2D on uniform and distorted meshes following [Leonard et al. 1996](https://doi.org/10.1175/1520-0493(1996)124<2588:CEUTSM>2.0.CO;2), [Chen et al. 2017](https://doi.org/10.1002/qj.3125)
- horizontal flow above a mountain on a basic terrain-following mesh ([Schär et al. 2002](https://doi.org/10.1175/1520-0493(2002)130<2459:ANTFVC>2.0.CO;2), [Shaw et al. 2017](https://doi.org/10.1016/j.jcp.2017.04.061))

Optionally
- deformational flow in 2D ([Lauritzen et al. 2012](https://doi.org/10.5194/gmd-5-887-2012); [Chen et al. 2017](https://doi.org/10.1002/qj.3125)) will need periodic BCs
- deformational flow on a spherical Earth following [Lauritzen et al. 2012](https://doi.org/10.5194/gmd-5-887-2012), although special high-order geometry might be necessary on the sphere ([Sjögreen 2012](https://doi.org/10.1007/s10915-011-9527-x))
- 3D solid body rotation ([Smolarkiewicz and Szmelter 2005](https://doi.org/10.1016/j.jcp.2004.12.021))


* [Overview of discretisation](http://www.datumedge.co.uk/publications/high-order-transport.pdf)
* [1D order of accuracy and cubicFit/highOrderFit matrix comparison](http://www.datumedge.co.uk/publications/matrix-comparison.pdf)

# Implementation plan

1. Decompose polyhedra into tetrahedra for moment calculation :white_check_mark: 
   * [`polyMeshTetDecomposition`](https://github.com/OpenFOAM/OpenFOAM-dev/tree/master/src/OpenFOAM/meshes/polyMesh/polyMeshTetDecomposition)
2. Cell volume and face area moment calculator in OpenFOAM -- 1 week
   * store cell moments in `volScalarField`s and face moments in `surfaceScalarField`s
   * in order to calculate and store face moments, need to deal with stencil faces as well as stencil cells
   * exclude all boundary faces from cell stencil, but should include them in face stencil 
   * this way I can reuse the existing halo exchange function, `extendedCellToFaceStencil::collectData()`
3. Unweighted least squares pseudo-inverse -- 3 days
4. Flux calculation using pseudo-inverse and face moments -- 3 days
5. Introduce multipliers for weighted least-squares -- 2 days
6. Stabilisation procedure for poor-quality meshes? -- 2 weeks

Some cubicFit code reuse should be possible:
* reuse stencil construction code from cubicFit (4×3 upwind-biased stencil on uniform rectangular mesh)
* reuse stability constraints?

## Test cases
- solid body rotation in 2D on uniform and distorted meshes following [Leonard et al. 1996](https://doi.org/10.1175/1520-0493(1996)124<2588:CEUTSM>2.0.CO;2), [Chen et al. 2017](https://doi.org/10.1002/qj.3125)
- horizontal flow above a mountain on a basic terrain-following mesh ([Schär et al. 2002](https://doi.org/10.1175/1520-0493(2002)130<2459:ANTFVC>2.0.CO;2), [Shaw et al. 2017](https://doi.org/10.1016/j.jcp.2017.04.061))

Optionally
- deformational flow in 2D ([Lauritzen et al. 2012](https://doi.org/10.5194/gmd-5-887-2012); [Chen et al. 2017](https://doi.org/10.1002/qj.3125)) will need periodic BCs
- deformational flow on a spherical Earth following [Lauritzen et al. 2012](https://doi.org/10.5194/gmd-5-887-2012), although special high-order geometry might be necessary on the sphere ([Sjögreen 2012](https://doi.org/10.1007/s10915-011-9527-x))
- 3D solid body rotation ([Smolarkiewicz and Szmelter 2005](https://doi.org/10.1016/j.jcp.2004.12.021))


* [Overview of discretisation](http://www.datumedge.co.uk/publications/high-order-transport.pdf)

# Implementation plan

1. Cell volume moment prototype (in python or C++ without OpenFOAM) -- 2 weeks
2. Cell volume and face area moment calculator -- 1 week
3. Unweighted least squares pseudo-inverse -- 3 days
4. Flux calculation using pseudo-inverse and face moments -- 3 days
5. Introduce multipliers for weighted least-squares -- 2 days
6. Stabilisation procedure for poor-quality meshes? -- 2 weeks?

Is there a library to help us with moment calculations?

Some cubicFit code reuse should be possible:
* reuse stencil construction code from cubicFit (4×3 upwind-biased stencil on uniform rectangular mesh)
* reuse stability constraints?

## Test cases
- solid body rotation in 2D on uniform and distorted meshes following [Leonard et al. 1996](https://doi.org/10.1175/1520-0493(1996)124<2588:CEUTSM>2.0.CO;2), [Chen et al. 2017](https://doi.org/10.1002/qj.3125)
- horizontal flow above a mountain on a basic terrain-following mesh ([Schär et al. 2002](https://doi.org/10.1175/1520-0493(2002)130<2459:ANTFVC>2.0.CO;2), [Shaw et al. 2017](https://doi.org/10.1016/j.jcp.2017.04.061))

Optionally
- deformational flow on a spherical Earth following [Lauritzen et al. 2012](https://doi.org/10.5194/gmd-5-887-2012)
- 3D solid body rotation ([Smolarkiewicz and Szmelter 2005](https://doi.org/10.1016/j.jcp.2004.12.021))

# Literature

- Formulae for polytope volume and surface moments [Sheynin and Tuzikov 2001](https://doi.org/10.1109/ICIP.2001.958220)
- A high-order-accurate unstructured mesh finite-volume scheme for the advection–diffusion equation, [Ollivier-Gooch and Van Altena 2002](https://doi.org/10.1006/jcph.2002.7159)
- [voFoam](https://arxiv.org/abs/1305.3417) [physics.flu-dyn]
  - Moment-of-Fluid method, ahn-shashkov2009, Geometric Algorithms for 3d Interface Reconstruction. In: Brewer, M. L., Marcum, D. (Eds.), Proceedings of the 16th International Meshing Roundtable. Springer Berlin Heidelberg,
pp. 405–422.
  - Patterned Interface Reconstruction, mosso2009, A smoothed two- and three-dimensional interface reconstruction
method. Computing and Visualization in Science 12, 365–381.
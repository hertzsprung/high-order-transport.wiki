# High-order finite volume transport for arbitrary polyhedral meshes

* Motivation
  * horizontal meshes: triangular icosahedra, hexagonal icosahedra, cubed sphere
  * vertical meshes: cut cell and slanted cell meshes have a mix of hexahedra, triangular prisms, pentagonal prisms :white_check_mark: 
  * OLAM uses triangular icosahedra with cut cells :white_check_mark: 
* Terminology
  * structured, unstructured, arbitrary/hybrid (sometimes also simply called 'unstructured')
  * compact (Gauss points), non-compact
* Existing literature
  1. What studies have used high-order finite volume transport for atmospheric models?
  2. What high-order finite volume transport schemes exist that are suitable for arbitrary polyhedral meshes?
  * Tsoutsanis and Drikakis 2016
  * Devendran et al. 2017
  * briefly explain Godunov method, flux matching, Riemann solver?
* cubicFit achieves only second-order convergence :white_check_mark: 
* but cubicFit uses a large non-compact stencil that should permit higher order convergence :white_check_mark: 
* Advection formulation
  * order-of-accuracy analysis
* 1D results :white_check_mark: 
  * 3/4-point stencils: `--uuu--uu--u--|--d-->`

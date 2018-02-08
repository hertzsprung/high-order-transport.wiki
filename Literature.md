* There are lots of high-order finite volume methods that use compact stencils for tetrahedral meshes, but not for arbitrary polyhedra (presumably because it's no longer obvious where the Gauss points are positioned)
* There's a lot of ENO/WENO literature, but it's harder to do on multidimensional unstructured meshes ([Clain et al. 2011](https://doi.org/10.1016/j.jcp.2011.02.026))

## High-order finite volume methods applied to atmospheric models

**[Waruszewski et al. 2018](https://doi.org/10.1016/j.jcp.2018.01.005)** *MPDATA: Third-order accuracy for variable flows*

* Lax-Wendroff with Cauchy-Kowalevski procedure, calculates error-compensating velocity field, only needs single time stage
* only requires two passes (initial and correction), no iterative corrections
* RHS forcings can be roughly and make high-order convergence unattainable
* **even if high-order convergence is unattainable, high-order schemes can still reduce dispersion and diffusion errors**
* **high-order can be more cost effective than finer mesh spacing**

**[Tsoutsanis and Drikakis 2016a](https://www.eccomas2016.org/proceedings/pdf/8406.pdf)**, **[Tsoutsanis and Drikakis 2016b](https://doi.org/10.1166/jcsmd.2016.1104)** (see below)

**[McCorquodale et al. 2015](https://doi.org/10.2140/camcos.2015.10.121)** *An adaptive multiblock high-order finite-volume method for solving the shallow-water equations on the sphere*
<br />
**[McCorquodale and Colella 2011](https://doi.org/10.2140/camcos.2011.6.1)** *A high-order finite-volume method for conservation laws on locally refined grids*
<br />
**[Colella et al. 2011](https://doi.org/10.1016/j.jcp.2010.12.044)** *High-order, finite-volume methods in mapped coordinates*

* **fourth-order avoids second-order artifacts at cubed-sphere panel boundaries**
* mesh discontinuity (such as in AMR) loses one order of convergence -- is this necessarily always true?

**[Li et al. 2015](https://doi.org/10.1002/qj.2504)** *A high-order multi-moment constrained finite-volume global shallow-water model on the Yin-Yang grid*
<br />
**[Li et al. 2013](https://doi.org/10.1007/s00376-013-2217-x)** *An accurate multimoment constrained finite volume transport model on Yin-Yang grids*
**[Ii and Xiao 2010](https://doi.org/10.1016/j.jcp.2009.11.008)** *A global shallow water model using high order multi-moment constrained finite volume method and icosahedral grid*

* multi-moment constrained finite volume (MCV) method
* extra, equispaced DoFs per cell

**[Katta et al. 2015a](https://doi.org/10.1016/j.amc.2015.04.053)** *High-order finite volume shallow water model on the cubed-sphere: 1D reconstruction scheme*

**[Katta et al. 2015b](https://doi.org/10.1175/MWR-D-13-00176.1)** *High-order finite-volume transport on the cubed sphere: comparison between 1D and 2D reconstruction schemes*

* cubed-sphere

**[Ullrich 2014](https://doi.org/10.1002/qj.2226)** *Understanding the treatment of waves in atmospheric models. Part 1: The shortest resolved waves of the 1D linearized shallow-water equations*

* **fourth-order doubles the effective resolution compared to second-order**

**[Ullrich and Jablonowski 2012](https://doi.org/10.1016/j.jcp.2012.04.024)** *MCore: A non-hydrostatic atmospheric dynamical core utilizing high-order finite-volume methods*

* cubed-sphere
* use 4th-order method to **"accurately capture the correct dispersive behavior of low-to mid-frequency horizontal waves"** ... "we do not generally expect to obtain fourth-order convergence except in very idealized circumstances"

**[Ullrich and Jablonowski 2012](https://doi.org/10.1175/MWR-D-10-05073.1)** *Operator-split Runge–Kutta–Rosenbrock methods for nonhydrostatic atmospheric models*

* mostly about timestepping

**[Ullrich et al. 2010](https://doi.org/10.1016/j.jcp.2010.04.044)** *High-order finite-volume methods for the shallow-water equations on the sphere*

* based on MUSCL techniques
* approximate Riemann solver, AUSM+
* cubed-sphere

**[Sjögreen 2012](https://doi.org/10.1007/s10915-011-9527-x)** *High order finite difference and finite volume methods for advection on the sphere*

* 3rd-order and 4th-order FV schemes on hexagonal icosahedra, but convergence wasn't verified afaict
* non-compact stencils, exact solution (not least-squares)
* requires Gauss points and quadratures, don't entirely understand the formulation yet
* 2D spherical shell formulation, not sure how it generalises to 3D

**[Lashley 2002](http://ethos.bl.uk/OrderDetails.do?uin=uk.bl.ethos.394176)** *Automatic generation of accurate advection schemes on unstructured grids and their application to meteorological problems*

* arbitrary polyhedra
* never verified order of convergence

**[Prather 1986](https://doi.org/10.1029/JD091iD06p06671)** *Numerical advection by conservation of second-order moments*

## Existing high-order finite volume techniques

**[Costa et al. 2017](https://doi.org/10.1016/j.jcp.2017.07.047)** *A sixth-order finite volume scheme for the steady-state incompressible Stokes equations on staggered unstructured meshes*
<br/>
**[Clain et al. 2013](https://doi.org/10.1016/j.cma.2013.08.003/)** *A sixth-order finite volume method for multidomain convection–diffusion problem with discontinuous coefficients*

* mentioned by Hans Johansen
* high-order finite volume compressible Euler/N--S in 2D/3D [38,33,28,12]
* **"compact stencils are very complicated for unstructured meshes"**
* high-order unstructured FV has been done with mesh-free moving least squares [37,44]
* uses k-exact polynomials from Barth/Frederickson

### Arbitrary polyhedral meshes

**[Devendran et al. 2017](https://doi.org/10.2140/camcos.2017.12.51)**
*A fourth-order Cartesian grid embedded boundary method for Poisson's equation* ([preprint](https://arxiv.org/abs/1411.4283))
<br />
**[Schwartz et al. 2015](https://doi.org/10.2140/camcos.2015.10.83)** *High-accuracy embedded boundary grid generation using the divergence theorem* ([PDF](https://www.researchgate.net/publication/277641360_High-accuracy_embedded_boundary_grid_generation_using_the_divergence_theorem))

* quadrilaterals with cut cells
* non-compact
* should extend to arbitrary polyhedra
* high-order moments
* Possion's equation

**[Simmonds et al. 2016](https://www.eccomas2016.org/proceedings/pdf/8545.pdf)** *Implementation of a low-mach number modification for high-order finite-volume schemes for arbitrary hybrid unstructured meshes*

* arbitrary polyhedra
* Godunov type scheme
* non-compact

**[Tsoutsanis and Drikakis 2016a](https://www.eccomas2016.org/proceedings/pdf/8406.pdf)** *Addressing the challenges of implementation of high-order finite-volume schemes for atmospheric dynamics on unstructured meshes*
<br />
**[Tsoutsanis and Drikakis 2016b](https://doi.org/10.1166/jcsmd.2016.1104)** *A high-order finite-volume method for atmospheric flows on unstructured grids* (inter-library loan requested)

* WENO scheme
* arbitrary polyhedra
* non-compact
* rising bubble test

**[Wolf and Azevedo 2007](https://doi.org/10.1002/fld.1469)** *High-order ENO and WENO schemes for unstructured grids*

* WENO scheme
* arbitrary polyhedra
* Godunov type scheme
* non-compact

### Triangular/tetrahedral meshes

**[Ollivier-Gooch and Van Altena 2002](https://doi.org/10.1006/jcph.2002.7159)** *A high-order-accurate unstructured mesh finite-volume scheme for the advection–diffusion equation*
<br />
**[Van Alterna 1999](http://tetra.mech.ubc.ca/ANSLab/publications/VanAltena-thesis.pdf)** *High-order finite-volume discretisations for solving a modified advection–diffusion problem on unstructured triangular meshes*

* triangles (but Van Alterna 1999 says it should generalise?)
* high-order moments
* non-compact
* advection--diffusion


**[Dumbser et al. 2007](https://doi.org/10.1016/j.jcp.2007.04.004)** *Quadrature-free non-oscillatory finite volume schemes on unstructured meshes for nonlinear hyperbolic systems*
<br />
**[Dumbser and Käser 2007](https://doi.org/10.1016/j.jcp.2006.06.043)** *Arbitrary high order non-oscillatory finite volume schemes on unstructured meshes for linear hyperbolic systems*
<br />
**[Dumbser et al. 2006](https://doi.org/10.1007/3-540-31768-6_11)** *Arbitrary high order finite volume schemes for linear wave propagation*
<br />
**[Dumbser and Munz 2006](https://doi.org/10.1007/978-3-540-92779-2_33)** *Arbitrary high order finite volume schemes on unstructured meshes*

* ADER (Arbitrary DERivative) overcomes computational efficiency barrier for RK schemes beyond 4th order
* Cauchy–Kovalewski procedure
* triangles

**[Barth and Frederickson 1990](http://arrow.utias.utoronto.ca/~groth/aer1319/Handouts/Additional_Reading_Material/VKILectureNotes-1994-barth.pdf)** *Higher Order Solution of the Euler Equations on Unstructured Grids Using
Quadratic Reconstruction*
<br />
**Barth 1992** *Aspects of unstructured grids and finite-volume solvers for the Euler and Navier–Stokes equations*

* non-compact
* k-exact polynomial reconstruction

**[Agarwal and Halt 1999](https://doi.org/10.1002/(SICI)1097-0363(19990915)31:1<121::AID-FLD959>3.0.CO;2-S)** *A compact high-order unstructured grids method for the solution of Euler equations*

* compact
* Gauss points
* triangles

**[Abgrall 1994](https://doi.org/10.1006/jcph.1994.1148)** *On essentially non-oscillatory schemes on unstructured meshes: analysis and implementation* (in UoR's off-site collection of dead trees)

## Volume and face moment calculations

**[Tuzikov et al. 2003](https://doi.org/10.1016/S0031-3203(03)00127-4)** *Computation of volume and surface body moments*
<br />
**[Sheynin and Tuzikov 2001](https://doi.org/10.1109/ICIP.2001.958220)** *Formulae for polytope volume and surface moments*

## Miscellaneous

**[Mengaldo et al. 2018](https://doi.org/10.1016/j.jcp.2017.12.019)** *Spatial eigensolution analysis of energy-stable flux reconstruction schemes and influence of the numerical flux on accuracy and robustness*
<br />

- [voFoam](https://arxiv.org/abs/1305.3417) [physics.flu-dyn]
  - Moment-of-Fluid method, ahn-shashkov2009, Geometric Algorithms for 3d Interface Reconstruction. In: Brewer, M. L., Marcum, D. (Eds.), Proceedings of the 16th International Meshing Roundtable. Springer Berlin Heidelberg,
pp. 405–422.
  - Patterned Interface Reconstruction, mosso2009, A smoothed two- and three-dimensional interface reconstruction
method. Computing and Visualization in Science 12, 365–381.

## Literature questions

- how else has high-order finite volume been achieved?
- who else has achieved it on arbitrary polyhedra? :white_check_mark: 
- what are pros and cons of compact/non-compact stencils?
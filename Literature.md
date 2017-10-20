## Existing high-order techniques

**[Devendran et al. 2017](https://doi.org/10.2140/camcos.2017.12.51)**
*A fourth-order Cartesian grid embedded boundary method for Poisson's equation* ([preprint](https://arxiv.org/abs/1411.4283))

* quadrilaterals with cut cells
* should extend to arbitrary polyhedra
* high-order moments
* Possion's equation

**[Ollivier-Gooch and Van Altena 2002](https://doi.org/10.1006/jcph.2002.7159)** *A high-order-accurate unstructured mesh finite-volume scheme for the advection–diffusion equation*

* triangles
* high-order moments
* advection--diffusion

**[Simmonds et al. 2016](https://www.eccomas2016.org/proceedings/pdf/8545.pdf)** *Implementation of a low-mach number modification for high-order finite-volume schemes for arbitrary hybrid unstructured meshes*

* arbitrary polyhedra
* Godunov type scheme

**[Tsoutsanis and Drikakis 2016a](https://www.eccomas2016.org/proceedings/pdf/8406.pdf)** *Addressing the challenges of implementation of high-order finite-volume schemes for atmospheric dynamics on unstructured meshes*
<br />
**[Tsoutsanis and Drikakis 2016b](https://doi.org/10.1166/jcsmd.2016.1104)** *A high-order finite-volume method for atmospheric flows on unstructured grids* (inter-library loan requested)

* WENO scheme
* arbitrary polyhedra
* rising bubble test

**[Dumbser et al. 2007](https://doi.org/10.1016/j.jcp.2007.04.004)** *Quadrature-free non-oscillatory finite volume schemes on unstructured meshes for nonlinear hyperbolic systems*

* Cauchy–Kovalewski procedure
* triangles

**[Barth and Frederickson 1990](http://arrow.utias.utoronto.ca/~groth/aer1319/Handouts/Additional_Reading_Material/VKILectureNotes-1994-barth.pdf)** *Higher Order Solution of the Euler Equations on Unstructured Grids Using
Quadratic Reconstruction*
<br />
**Barth 1992** *Aspects of unstructured grids and finite-volume solvers for the Euler and Navier–Stokes equations*

## Volume and face moments

**[Sheynin and Tuzikov 2001](https://doi.org/10.1109/ICIP.2001.958220)** *Formulae for polytope volume and surface moments*

## Miscellaneous
- [voFoam](https://arxiv.org/abs/1305.3417) [physics.flu-dyn]
  - Moment-of-Fluid method, ahn-shashkov2009, Geometric Algorithms for 3d Interface Reconstruction. In: Brewer, M. L., Marcum, D. (Eds.), Proceedings of the 16th International Meshing Roundtable. Springer Berlin Heidelberg,
pp. 405–422.
  - Patterned Interface Reconstruction, mosso2009, A smoothed two- and three-dimensional interface reconstruction
method. Computing and Visualization in Science 12, 365–381.

## Literature questions

- how else has high-order finite volume been achieved?
- who else has achieved it on arbitrary polyhedra?
- to what domains have techniques been applied?
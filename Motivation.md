## What is the motivation for high-order transport schemes?
  - it's more efficient than increasing mesh resolution ([Waruszewski et al. 2018](https://doi.org/10.1016/j.jcp.2018.01.005), more citations needed, controversial)

What are the disadvantages of high-order?
 - high-order convergence relies on sufficient smoothness but rough fields are common in the atmosphere ([Holdaway et al. 2008](https://doi.org/10.1002/fld.1644))
 - spurious oscillations? (e.g. think: cubic polynomials can be more oscillatory than linear or quadratic)

## Review (classes of) high-order schemes already tried in atmospheric models
  - what was the motivation for their particular formulation?
  - are they designed for particular types of mesh?
  - how do they behave in the presence of mesh distortions?
  - what are their computational characteristics?
  - what tests were performed?

### Lax-Wendroff
* Cauchy-Kowalevski procedure

### Godunov/MUSCL methods
* Riemann solvers

## Review classes of high-order schemes that haven't been tried in atmospheric models
  - do any obtain higher-order convergence with less smooth fields?

* WENO